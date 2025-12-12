# Реализация теней методом Shadow Mapping в Vulkan

## Введение

В данной лабораторной работе я реализовал тени от направленного источника света методом **Shadow Mapping**. Этот метод является стандартным подходом для рендеринга теней в реальном времени и используется в большинстве современных игр и приложений.

### Принцип работы Shadow Mapping

Shadow Mapping работает в два прохода:

1. **Shadow Pass**: Рендерим сцену с точки зрения источника света, записывая только глубину в специальную текстуру (shadow map)
2. **Main Pass**: При рендеринге основной сцены для каждого пикселя проверяем, "видит" ли его источник света, сравнивая глубину пикселя с значением в shadow map

Если пиксель находится дальше от источника света, чем записанное в shadow map значение — значит между ним и светом есть другой объект, и пиксель находится в тени.

---

## 1. Подготовка матрицы проекции для направленного источника света

### Теория

Для направленного света (как солнце) используется **ортографическая проекция**, потому что лучи солнца параллельны — источник находится бесконечно далеко. В отличие от перспективной проекции, ортографическая сохраняет параллельность линий.

**Light Space Matrix** — это комбинация двух матриц:
- **View Matrix**: определяет позицию и направление "камеры света"
- **Projection Matrix**: определяет область видимости света (ортографическая для направленного света)

### Реализация

В файле `testbed/main.cpp` в функции `update()` я вычисляю Light Space Matrix:

```cpp
// =============================================================================
// ВЫЧИСЛЕНИЕ LIGHT SPACE MATRIX (Матрицы пространства источника света)
// =============================================================================
// Light Space Matrix преобразует мировые координаты в координаты с точки
// зрения источника света. Это ключевая матрица для shadow mapping.
//
// Для направленного света (солнце) используем ОРТОГРАФИЧЕСКУЮ проекцию,
// потому что лучи солнца параллельны (свет бесконечно далеко).
// =============================================================================

// Нормализуем направление света
veekay::vec3 light_dir = veekay::vec3::normalized(directional_light.direction);

// Позиционируем "виртуальную камеру" света позади сцены
// Умножаем направление на -15, чтобы отодвинуть камеру назад
veekay::vec3 light_pos = light_dir * -15.0f;

// View Matrix: смотрим из позиции света на центр сцены (0,0,0)
// look_at(eye, target, up) создаёт матрицу вида
veekay::mat4 light_view = veekay::mat4::look_at(light_pos, {0.0f, 0.0f, 0.0f}, {0.0f, 1.0f, 0.0f});

// Projection Matrix: ОРТОГРАФИЧЕСКАЯ проекция для направленного света
// ortho(left, right, bottom, top, near, far)
// Определяет "коробку" видимости: все объекты внутри попадут в shadow map
// -10 до 10 по X и Y охватывает нашу сцену (пол 10x10)
veekay::mat4 light_projection = veekay::mat4::ortho(-10.0f, 10.0f, -10.0f, 10.0f, 0.1f, 50.0f);

// Итоговая матрица = View * Projection
// Преобразует мировые координаты → координаты в пространстве света → clip space
veekay::mat4 light_space_matrix = light_view * light_projection;

// Сохраняем глобально для использования в shadow pass
global_light_space_matrix = light_space_matrix;
```

### Объяснение

- `light_dir` — нормализованное направление света
- `light_pos = light_dir * -15.0f` — позиционируем виртуальную "камеру света" на расстоянии 15 единиц в направлении, противоположном свету
- `look_at()` создаёт View Matrix, которая "смотрит" из позиции света на центр сцены
- `ortho(-10, 10, -10, 10, 0.1, 50)` создаёт ортографическую проекцию размером 20x20 единиц, покрывающую нашу сцену

Эта матрица передаётся в uniform буфер и используется как в shadow pass (для рендеринга глубины), так и во fragment shader (для проверки теней).

---

## 2. Подготовка текстуры глубины (Shadow Map)

### Теория

Shadow Map — это специальная текстура, которая хранит только значения глубины (depth). Формат `D32_SFLOAT` обеспечивает 32-битную точность с плавающей запятой, что важно для минимизации артефактов.

### Объявление ресурсов

В файле `testbed/main.cpp` объявляю Vulkan-ресурсы для shadow map:

```cpp
// =============================================================================
// SHADOW MAPPING - Ресурсы для реализации теней
// =============================================================================
// Shadow Mapping - техника рендеринга теней в реальном времени.
// Принцип работы:
// 1. Рендерим сцену с точки зрения источника света в специальную текстуру (shadow map)
// 2. В shadow map записывается только глубина (расстояние от света до ближайшей поверхности)
// 3. При рендеринге основной сцены для каждого пикселя проверяем:
//    - Вычисляем расстояние от пикселя до источника света
//    - Сравниваем с значением из shadow map
//    - Если пиксель дальше чем значение в shadow map → он в тени
// =============================================================================

// Размер shadow map текстуры (2048x2048 пикселей)
// Больший размер = более детальные тени, но больше памяти и вычислений
constexpr uint32_t shadow_map_size = 2048;

// Vulkan Image для хранения shadow map (depth-only текстура)
VkImage shadow_map_image;

// Память GPU для shadow map
VkDeviceMemory shadow_map_memory;

// Image View - позволяет шейдерам читать shadow map как текстуру
VkImageView shadow_map_view;

// Sampler с включённым сравнением глубины (для PCF фильтрации)
VkSampler shadow_map_sampler;

// Формат shadow map - 32-битная float глубина для максимальной точности
VkFormat shadow_map_format = VK_FORMAT_D32_SFLOAT;
```

### Создание Shadow Map Image

```cpp
// ---------------------------------------------------------------------
// ШАГ 1: Создание Vulkan Image для shadow map
// ---------------------------------------------------------------------
// Shadow map - это 2D текстура с форматом глубины (D32_SFLOAT).
// Используется как:
// - DEPTH_STENCIL_ATTACHMENT - для записи глубины в shadow pass
// - SAMPLED - для чтения в основном рендер-пассе
VkImageCreateInfo image_info{
    .sType = VK_STRUCTURE_TYPE_IMAGE_CREATE_INFO,
    .imageType = VK_IMAGE_TYPE_2D,
    .format = shadow_map_format,                    // D32_SFLOAT - 32-bit float глубина
    .extent = {shadow_map_size, shadow_map_size, 1}, // 2048x2048 пикселей
    .mipLevels = 1,                                  // Без mip-уровней
    .arrayLayers = 1,                                // Один слой
    .samples = VK_SAMPLE_COUNT_1_BIT,                // Без мультисэмплинга
    .tiling = VK_IMAGE_TILING_OPTIMAL,               // Оптимальный формат для GPU
    .usage = VK_IMAGE_USAGE_DEPTH_STENCIL_ATTACHMENT_BIT | VK_IMAGE_USAGE_SAMPLED_BIT,
    .sharingMode = VK_SHARING_MODE_EXCLUSIVE,
    .initialLayout = VK_IMAGE_LAYOUT_UNDEFINED,
};

if (vkCreateImage(device, &image_info, nullptr, &shadow_map_image) != VK_SUCCESS)
{
    std::cerr << "Failed to create shadow map image\n";
    return;
}
```

### Выделение памяти GPU

```cpp
// ---------------------------------------------------------------------
// ШАГ 2: Выделение памяти GPU для shadow map
// ---------------------------------------------------------------------
// Ищем тип памяти DEVICE_LOCAL - это память на самом GPU,
// самая быстрая для рендеринга
VkMemoryRequirements mem_requirements;
vkGetImageMemoryRequirements(device, shadow_map_image, &mem_requirements);

VkPhysicalDeviceMemoryProperties mem_properties;
vkGetPhysicalDeviceMemoryProperties(physical_device, &mem_properties);

uint32_t memory_type_index = UINT32_MAX;
for (uint32_t i = 0; i < mem_properties.memoryTypeCount; ++i)
{
    if ((mem_requirements.memoryTypeBits & (1 << i)) &&
        (mem_properties.memoryTypes[i].propertyFlags & VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT))
    {
        memory_type_index = i;
        break;
    }
}

VkMemoryAllocateInfo alloc_info{
    .sType = VK_STRUCTURE_TYPE_MEMORY_ALLOCATE_INFO,
    .allocationSize = mem_requirements.size,
    .memoryTypeIndex = memory_type_index,
};

vkAllocateMemory(device, &alloc_info, nullptr, &shadow_map_memory);
vkBindImageMemory(device, shadow_map_image, shadow_map_memory, 0);
```

### Создание Image View

```cpp
// ---------------------------------------------------------------------
// ШАГ 3: Создание Image View для shadow map
// ---------------------------------------------------------------------
// Image View позволяет шейдерам "видеть" image как текстуру.
// Указываем, что это depth-текстура (VK_IMAGE_ASPECT_DEPTH_BIT)
VkImageViewCreateInfo view_info{
    .sType = VK_STRUCTURE_TYPE_IMAGE_VIEW_CREATE_INFO,
    .image = shadow_map_image,
    .viewType = VK_IMAGE_VIEW_TYPE_2D,
    .format = shadow_map_format,
    .subresourceRange = {
        .aspectMask = VK_IMAGE_ASPECT_DEPTH_BIT, // Только глубина, без stencil
        .baseMipLevel = 0,
        .levelCount = 1,
        .baseArrayLayer = 0,
        .layerCount = 1,
    },
};

vkCreateImageView(device, &view_info, nullptr, &shadow_map_view);
```

### Объяснение

- **VK_FORMAT_D32_SFLOAT** — формат 32-битной глубины с плавающей запятой, обеспечивает максимальную точность
- **VK_IMAGE_USAGE_DEPTH_STENCIL_ATTACHMENT_BIT** — позволяет использовать image как depth attachment при рендеринге
- **VK_IMAGE_USAGE_SAMPLED_BIT** — позволяет сэмплировать image в шейдерах
- **VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT** — память находится на GPU, что обеспечивает максимальную производительность

---

## 3. Использование Vulkan Dynamic Rendering для Shadow Pass

### Теория

**Dynamic Rendering** (расширение VK_KHR_dynamic_rendering, ставшее частью Vulkan 1.3) — это упрощённый способ начать рендеринг без создания отдельных Render Pass и Framebuffer объектов. Вместо этого используются функции `vkCmdBeginRendering` и `vkCmdEndRendering`.

Shadow Pass рендерит сцену с точки зрения источника света, записывая **только глубину** (без цвета). Это быстрее обычного рендеринга, так как не нужно выполнять fragment shader для вычисления цвета.

### Реализация Shadow Pass

В файле `testbed/main.cpp` в функции `render()`:

```cpp
// =============================================================================
// SHADOW PASS - Первый проход рендеринга для создания карты теней
// =============================================================================
// Shadow Pass - это отдельный рендер-проход, где мы рисуем сцену с точки
// зрения источника света. Записываем ТОЛЬКО ГЛУБИНУ в shadow map.
//
// Этапы Shadow Pass:
// 1. Переводим shadow map в режим записи глубины (Image Layout Transition)
// 2. Очищаем shadow map значением 1.0 (максимальная глубина)
// 3. Рендерим всю геометрию с матрицей света (без текстур, только глубина)
// 4. Переводим shadow map в режим чтения для основного прохода
// =============================================================================

auto run_shadow_pass = [&](VkImage image, VkImageView view, 
                           const veekay::mat4 &light_matrix, const char *name)
{
    // -----------------------------------------------------------------
    // ЭТАП 1: Image Layout Transition - подготовка shadow map к записи
    // -----------------------------------------------------------------
    // В Vulkan текстуры имеют "layout" - режим использования.
    // Перед записью глубины нужно перевести в DEPTH_STENCIL_ATTACHMENT_OPTIMAL
    VkImageMemoryBarrier barrier{
        .sType = VK_STRUCTURE_TYPE_IMAGE_MEMORY_BARRIER,
        .srcAccessMask = 0,                                           
        .dstAccessMask = VK_ACCESS_DEPTH_STENCIL_ATTACHMENT_WRITE_BIT,
        .oldLayout = VK_IMAGE_LAYOUT_UNDEFINED,                       
        .newLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL,
        .srcQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED,
        .dstQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED,
        .image = image,
        .subresourceRange = {
            .aspectMask = VK_IMAGE_ASPECT_DEPTH_BIT,
            .baseMipLevel = 0,
            .levelCount = 1,
            .baseArrayLayer = 0,
            .layerCount = 1,
        },
    };

    vkCmdPipelineBarrier(cmd,
                         VK_PIPELINE_STAGE_TOP_OF_PIPE_BIT,
                         VK_PIPELINE_STAGE_EARLY_FRAGMENT_TESTS_BIT,
                         0, 0, nullptr, 0, nullptr, 1, &barrier);
```

### Настройка Dynamic Rendering

```cpp
    // -----------------------------------------------------------------
    // ЭТАП 2: Настройка рендеринга (Dynamic Rendering API)
    // -----------------------------------------------------------------
    // Используем Dynamic Rendering (Vulkan 1.3) вместо Render Pass
    VkRenderingAttachmentInfoKHR depth_attachment{
        .sType = VK_STRUCTURE_TYPE_RENDERING_ATTACHMENT_INFO_KHR,
        .imageView = view,
        .imageLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL,
        .loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR,   // Очистить перед рендером
        .storeOp = VK_ATTACHMENT_STORE_OP_STORE, // Сохранить после рендера
        .clearValue = {.depthStencil = {1.0f, 0}}, // Очистить в 1.0 (максимум)
    };

    VkRenderingInfoKHR rendering_info{
        .sType = VK_STRUCTURE_TYPE_RENDERING_INFO_KHR,
        .renderArea = {.offset = {0, 0}, .extent = {shadow_map_size, shadow_map_size}},
        .layerCount = 1,
        .colorAttachmentCount = 0,     // БЕЗ цветового attachment!
        .pColorAttachments = nullptr,  // Рендерим только глубину
        .pDepthAttachment = &depth_attachment,
    };

    // Начинаем рендеринг с помощью Dynamic Rendering API
    vkCmdBeginRenderingKHR(cmd, &rendering_info);
```

### Рендеринг геометрии

```cpp
    // Привязываем shadow pipeline (рисует только глубину)
    vkCmdBindPipeline(cmd, VK_PIPELINE_BIND_POINT_GRAPHICS, shadow_pipeline);

    // -----------------------------------------------------------------
    // ЭТАП 3: Рендеринг геометрии с матрицей источника света
    // -----------------------------------------------------------------
    // Передаём Light Space Matrix через Push Constants
    vkCmdPushConstants(cmd, shadow_pipeline_layout, VK_SHADER_STAGE_VERTEX_BIT, 
                       0, sizeof(veekay::mat4), &light_matrix);

    // Рисуем ВСЕ модели сцены
    for (size_t i = 0, n = models.size(); i < n; ++i)
    {
        const Model &model = models[i];
        const Mesh &mesh = model.mesh;

        // Привязываем буферы вершин и индексов
        vkCmdBindVertexBuffers(cmd, 0, 1, &mesh.vertex_buffer->buffer, &zero_offset);
        vkCmdBindIndexBuffer(cmd, mesh.index_buffer->buffer, 0, VK_INDEX_TYPE_UINT32);

        // Привязываем uniform буфер модели (для матрицы трансформации)
        uint32_t offset = i * model_uniforms_alignment;
        vkCmdBindDescriptorSets(cmd, VK_PIPELINE_BIND_POINT_GRAPHICS, shadow_pipeline_layout,
                                0, 1, &scene_descriptor_set, 1, &offset);

        // Рисуем модель - GPU запишет глубину в shadow map
        vkCmdDrawIndexed(cmd, mesh.indices, 1, 0, 0, 0);
    }

    // Завершаем рендеринг
    vkCmdEndRenderingKHR(cmd);
```

### Переход в режим чтения

```cpp
    // -----------------------------------------------------------------
    // ЭТАП 4: Переводим shadow map в режим чтения для шейдеров
    // -----------------------------------------------------------------
    barrier.srcAccessMask = VK_ACCESS_DEPTH_STENCIL_ATTACHMENT_WRITE_BIT;
    barrier.dstAccessMask = VK_ACCESS_SHADER_READ_BIT;
    barrier.oldLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL;
    barrier.newLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_READ_ONLY_OPTIMAL;

    vkCmdPipelineBarrier(cmd,
                         VK_PIPELINE_STAGE_LATE_FRAGMENT_TESTS_BIT,
                         VK_PIPELINE_STAGE_FRAGMENT_SHADER_BIT,
                         0, 0, nullptr, 0, nullptr, 1, &barrier);
};

// Выполняем shadow pass для направленного света
run_shadow_pass(shadow_map_image, shadow_map_view, global_light_space_matrix, "Directional");
```

### Объяснение

1. **Image Layout Transition** — в Vulkan текстуры должны быть в определённом "layout" для разных операций. Переводим из UNDEFINED в DEPTH_STENCIL_ATTACHMENT_OPTIMAL для записи
2. **VkRenderingInfoKHR** — описывает параметры рендеринга: область, attachments, операции загрузки/сохранения
3. **colorAttachmentCount = 0** — ключевой момент: мы НЕ рендерим цвет, только глубину
4. **clearValue = 1.0f** — очищаем глубину в максимальное значение (дальше всего от камеры)
5. **Push Constants** — быстрый способ передать Light Space Matrix в шейдер
6. **Финальный transition** — переводим в READ_ONLY layout для чтения во fragment shader

---

## 4. Создание Sampler с поддержкой сравнения (для PCF)

### Теория

**PCF (Percentage Closer Filtering)** — техника сглаживания краёв теней. Вместо одного сэмпла из shadow map берём несколько соседних и усредняем результат. Это создаёт мягкие края тени.

В Vulkan можно создать sampler с **функцией сравнения** (comparison function). При сэмплировании такой текстуры передаётся reference value, и sampler автоматически сравнивает его со значением из текстуры, возвращая 0.0 или 1.0.

### Реализация Sampler

В файле `testbed/main.cpp`:

```cpp
// ---------------------------------------------------------------------
// ШАГ 4: Создание Sampler с функцией сравнения для PCF
// ---------------------------------------------------------------------
// Sampler определяет как читать текстуру в шейдере.
// Ключевые параметры для shadow mapping:
// - compareEnable = TRUE: включает сравнение глубины
// - compareOp = LESS: возвращает 1.0 если сэмпл < reference, иначе 0.0
// - borderColor = WHITE: за пределами карты считаем "освещённым"
// - LINEAR фильтр: для PCF (Percentage Closer Filtering)
VkSamplerCreateInfo sampler_info{
    .sType = VK_STRUCTURE_TYPE_SAMPLER_CREATE_INFO,
    .magFilter = VK_FILTER_LINEAR,   // Линейная фильтрация для сглаживания
    .minFilter = VK_FILTER_LINEAR,
    .mipmapMode = VK_SAMPLER_MIPMAP_MODE_NEAREST,
    .addressModeU = VK_SAMPLER_ADDRESS_MODE_CLAMP_TO_BORDER,
    .addressModeV = VK_SAMPLER_ADDRESS_MODE_CLAMP_TO_BORDER,
    .addressModeW = VK_SAMPLER_ADDRESS_MODE_CLAMP_TO_BORDER,
    .mipLodBias = 0.0f,
    .anisotropyEnable = VK_FALSE,
    .maxAnisotropy = 1.0f,
    .compareEnable = VK_TRUE,        // ВАЖНО: включаем сравнение глубины!
    .compareOp = VK_COMPARE_OP_LESS, // Сравнение: sample < reference
    .minLod = 0.0f,
    .maxLod = 1.0f,
    .borderColor = VK_BORDER_COLOR_FLOAT_OPAQUE_WHITE, // Белый = освещено
    .unnormalizedCoordinates = VK_FALSE,
};

vkCreateSampler(device, &sampler_info, nullptr, &shadow_map_sampler);
```

### Объяснение ключевых параметров

| Параметр | Значение | Описание |
|----------|----------|----------|
| `compareEnable` | `VK_TRUE` | Включает режим сравнения глубины |
| `compareOp` | `VK_COMPARE_OP_LESS` | Возвращает 1.0 если значение из текстуры < reference |
| `magFilter/minFilter` | `VK_FILTER_LINEAR` | Линейная интерполяция для PCF |
| `addressMode` | `CLAMP_TO_BORDER` | За границами текстуры используется borderColor |
| `borderColor` | `FLOAT_OPAQUE_WHITE` | Белый (1.0) = освещено за пределами shadow map |

### Реализация PCF в Fragment Shader

В файле `shaders/shader.frag` я реализовал PCF вручную с ядром 3x3:

```glsl
// =============================================================================
// ФУНКЦИЯ ВЫЧИСЛЕНИЯ ТЕНЕЙ (Shadow Mapping с PCF)
// =============================================================================
float CalcShadow(vec4 lightSpacePos, vec3 normal, vec3 lightDir, sampler2DShadow shadowMap) {
    // ШАГ 1: Perspective Divide - преобразование в NDC
    vec3 projCoords = lightSpacePos.xyz / lightSpacePos.w;
    
    // ШАГ 2: Преобразование из NDC [-1,1] в текстурные координаты [0,1]
    projCoords.xy = projCoords.xy * 0.5 + 0.5;
    
    // ШАГ 3: Проверка границ shadow map
    if (projCoords.x < 0.0 || projCoords.x > 1.0 ||
        projCoords.y < 0.0 || projCoords.y > 1.0 ||
        projCoords.z > 1.0) {
        return 1.0; // Вне shadow map = полностью освещено
    }
    
    // ШАГ 4: Shadow Bias - борьба с "shadow acne"
    float bias = max(0.001 * (1.0 - dot(normal, lightDir)), 0.0001);
    float currentDepth = projCoords.z - bias;
    
    // ШАГ 5: PCF (Percentage Closer Filtering) - сглаживание краёв
    float shadow = 0.0;
    vec2 texelSize = 1.0 / textureSize(shadowMap, 0);
    
    // Проходим по 3x3 окрестности
    for (int x = -1; x <= 1; ++x) {
        for (int y = -1; y <= 1; ++y) {
            vec2 offset = vec2(x, y) * texelSize;
            // sampler2DShadow автоматически сравнивает глубину
            shadow += texture(shadowMap, vec3(projCoords.xy + offset, currentDepth));
        }
    }
    shadow /= 9.0; // Усредняем 9 сэмплов
    
    return shadow;
}
```

### Объяснение алгоритма PCF

1. **Perspective Divide** — преобразуем из clip space в NDC делением на W
2. **Координаты текстуры** — преобразуем из [-1,1] в [0,1] для сэмплирования
3. **Проверка границ** — за пределами shadow map считаем пиксель освещённым
4. **Shadow Bias** — небольшое смещение глубины для борьбы с артефактом "shadow acne" (полосатость на освещённых поверхностях)
5. **PCF 3x3** — берём 9 сэмплов в окрестности и усредняем. Это создаёт мягкие края тени

---

## 5. Использование Shadow Map во Fragment Shader

### Передача данных из Vertex Shader

В файле `shaders/shader.vert` я вычисляю позицию каждой вершины в пространстве источника света:

```glsl
// Входные данные
layout (location = 0) in vec3 v_position;
layout (location = 1) in vec3 v_normal;
layout (location = 2) in vec2 v_uv;

// Выходные данные для fragment shader
layout (location = 0) out vec3 f_world_pos;
layout (location = 1) out vec3 f_normal;
layout (location = 2) out vec2 f_uv;
layout (location = 3) out vec4 f_light_space_pos; // Позиция в пространстве света!

// Uniform с Light Space Matrix
layout (set = 0, binding = 0, std140) uniform SceneUniforms {
    mat4 view_projection;
    // ... другие поля ...
    mat4 light_space_matrix; // Матрица для shadow mapping
};

void main() {
    vec4 world_pos = model * vec4(v_position, 1.0);
    
    gl_Position = view_projection * world_pos;
    
    f_world_pos = world_pos.xyz;
    f_normal = mat3(transpose(inverse(model))) * v_normal;
    f_uv = v_uv;
    
    // КЛЮЧЕВОЙ МОМЕНТ: вычисляем позицию в пространстве источника света
    // Эти координаты будут использованы для проверки теней
    f_light_space_pos = light_space_matrix * world_pos;
}
```

### Объявление Shadow Map в Fragment Shader

```glsl
// Shadow map с типом sampler2DShadow (сравнение глубины)
layout (set = 0, binding = 3) uniform sampler2DShadow shadow_map;
```

### Применение теней в освещении Блинна-Фонга

В файле `shaders/shader.frag` в функции `main()`:

```glsl
void main() {
    vec3 norm = normalize(f_normal);
    vec3 viewDir = normalize(view_pos - f_world_pos);

    // Сэмплируем текстуру
    vec4 albedoSample = texture(albedo_map, uv);
    vec3 albedo = albedoSample.rgb * albedo_color;
    
    // -------------------------------------------------------------------------
    // ВЫЧИСЛЕНИЕ ТЕНИ
    // -------------------------------------------------------------------------
    vec3 lightDir = normalize(-directional_light.direction);
    float shadow = CalcShadow(f_light_space_pos, norm, lightDir, shadow_map);
    
    // -------------------------------------------------------------------------
    // ОСВЕЩЕНИЕ
    // -------------------------------------------------------------------------
    // Ambient - фоновое освещение (НЕ зависит от теней)
    vec3 result = ambient_color * albedo;

    // Направленный свет С ТЕНЯМИ
    result += CalcDirLight(directional_light, norm, viewDir, albedo, specMapIntensity, shadow);

    // Spotlight'ы
    for(int i = 0; i < spot_lights.length(); i++) {
        result += CalcSpotLight(spot_lights[i], norm, f_world_pos, viewDir, albedo, specMapIntensity);
    }

    final_color = vec4(result, albedoSample.a);
}
```

### Функция расчёта направленного света с тенью

```glsl
vec3 CalcDirLight(DirectionalLight light, vec3 normal, vec3 viewDir, 
                  vec3 albedo, float specIntensity, float shadow) {
    vec3 lightDir = normalize(-light.direction);
    
    // Diffuse - рассеянный свет (модель Ламберта)
    float diff = max(dot(normal, lightDir), 0.0);
    
    // Specular - зеркальный блик (модель Блинна-Фонга)
    vec3 halfwayDir = normalize(lightDir + viewDir);
    float spec = pow(max(dot(normal, halfwayDir), 0.0), shininess);
    
    vec3 diffuse = light.color * diff * albedo;
    vec3 specular = light.color * spec * specular_color * specIntensity;
    
    // ПРИМЕНЯЕМ ТЕНЬ: умножаем на shadow factor
    // shadow = 1.0 → полный свет
    // shadow = 0.0 → полная тень
    return (diffuse + specular) * shadow;
}
```

### Объяснение

- **shadow factor** — значение от 0 до 1, определяющее степень затенения
- **Ambient не умножается на shadow** — даже в тени остаётся минимальное освещение
- **Diffuse и Specular умножаются на shadow** — прямой свет блокируется в тени
- **Модель Блинна-Фонга** использует halfway vector для расчёта бликов, что более корректно физически

---

## 6. Демонстрация всех техник

### Итоговая сцена

В моей работе демонстрируются все изученные техники:

1. **Освещение по модели Блинна-Фонга**:
   - Ambient (фоновое) освещение
   - Diffuse (рассеянное) освещение с учётом нормалей
   - Specular (зеркальные) блики с использованием halfway vector

2. **Наложение текстур**:
   - Текстуры материалов (дерево, металл, кирпич)
   - UV-маппинг для кубов и плоскости
   - Различные материалы с разными свойствами (shininess, specular color)

3. **Тени (Shadow Mapping)**:
   - Направленный источник света с тенями
   - PCF фильтрация для мягких краёв
   - Shadow bias для предотвращения артефактов

### Материалы в сцене

```cpp
// Пол - кирпич (шероховатый, матовый)
.specular_color = {0.1f, 0.1f, 0.1f},
.shininess = 8.0f,

// Дерево (сатиновый финиш)
.specular_color = {0.2f, 0.18f, 0.15f},
.shininess = 24.0f,

// Металл (полированный, блестящий)
.specular_color = {0.9f, 0.9f, 0.95f},
.shininess = 256.0f,
```

### Источники света

- **Направленный свет** (солнце) — создаёт тени, имитирует дневное освещение
- **Два Spotlight'а** (красный и синий) — создают цветное акцентное освещение

---

## Заключение

В данной работе я реализовал полноценную систему теней методом Shadow Mapping с использованием современных возможностей Vulkan API:

1. Создал depth-only текстуру для хранения карты глубины
2. Использовал ортографическую проекцию для направленного света
3. Применил Vulkan Dynamic Rendering для shadow pass
4. Реализовал PCF фильтрацию для сглаживания краёв теней
5. Интегрировал тени в модель освещения Блинна-Фонга

Все техники работают совместно, создавая реалистичное изображение с текстурами, освещением и тенями.

