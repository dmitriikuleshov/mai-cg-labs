# Реализация теней методом Shadow Mapping в Vulkan

---

## Часть 1: Что такое тени и почему их сложно рендерить

### Проблема теней в компьютерной графике

В реальном мире тени возникают, когда свет не может достичь поверхности из-за препятствия. Наши глаза видят тень как затемнённую область. Но в компьютерной графике мы рендерим сцену попиксельно, и для каждого пикселя нужно ответить на вопрос: **"Видит ли источник света этот пиксель?"**

Это сложный вопрос, потому что требует знания о **всей геометрии сцены**. Когда мы рисуем пиксель на экране, мы знаем только его позицию — но не знаем, есть ли между ним и светом другие объекты.

### Идея Shadow Mapping

**Shadow Mapping** решает эту проблему элегантным способом: мы рендерим сцену **дважды**.

**Первый проход (Shadow Pass):**

-   Ставим "камеру" в позицию источника света
-   Рендерим сцену, но записываем только **глубину** (расстояние от света до объекта)
-   Результат сохраняем в текстуру — это и есть **Shadow Map**

**Второй проход (Main Pass):**

-   Рендерим сцену нормально, с камеры игрока
-   Для каждого пикселя вычисляем: "Какое расстояние от этого пикселя до источника света?"
-   Сравниваем с значением в Shadow Map
-   Если пиксель **дальше** чем записано в Shadow Map — значит, между ним и светом что-то есть, и пиксель **в тени**

### Почему это работает?

Shadow Map хранит расстояние до **ближайшего** объекта, который видит свет. Если наш пиксель находится на том же расстоянии — он освещён (это и есть тот ближайший объект). Если дальше — значит, ближайший объект загораживает свет.

---

## Часть 2: Матрица преобразования в пространство источника света

### Что такое "пространство источника света"?

В 3D графике мы постоянно преобразуем координаты между разными **системами координат** (пространствами):

-   **Local Space** — координаты относительно центра объекта
-   **World Space** — координаты в общей системе координат сцены
-   **View Space** — координаты относительно камеры (камера в центре, смотрит вдоль оси Z)
-   **Clip Space** — координаты после проекции, готовые для растеризации

Для Shadow Mapping нам нужно ещё одно пространство — **Light Space**. Это как View Space, но "камера" находится в позиции источника света и смотрит в направлении света.

### Зачем нужна Light Space Matrix?

Light Space Matrix преобразует точку из World Space в Light Space. Это нужно для двух целей:

1. **В Shadow Pass**: чтобы нарисовать сцену "глазами света" и записать глубину
2. **В Main Pass**: чтобы узнать, какой пиксель Shadow Map соответствует текущему пикселю

### Как строится матрица?

Light Space Matrix = **View Matrix** × **Projection Matrix**

#### View Matrix (матрица вида)

View Matrix "переносит" весь мир так, чтобы камера оказалась в начале координат и смотрела вдоль оси Z. Для источника света мы делаем то же самое — "переносим" мир так, чтобы свет оказался в центре.

Функция `look_at(eye, target, up)` строит такую матрицу:

-   `eye` — позиция "камеры" (источника света)
-   `target` — куда смотрит камера (обычно центр сцены)
-   `up` — вектор "вверх" для ориентации

```cpp
// Направление света (куда светит)
veekay::vec3 light_dir = veekay::vec3::normalized(directional_light.direction);

// Позиция "камеры света" — отодвигаем назад вдоль направления света
// Умножаем на -15, потому что direction указывает КУДА светит свет,
// а нам нужно поставить камеру ОТКУДА светит
veekay::vec3 light_pos = light_dir * -15.0f;

// Строим View Matrix: камера в light_pos, смотрит на центр сцены (0,0,0)
veekay::mat4 light_view = veekay::mat4::look_at(
    light_pos,           // Откуда смотрим
    {0.0f, 0.0f, 0.0f},  // Куда смотрим (центр сцены)
    {0.0f, 1.0f, 0.0f}   // Вектор "вверх"
);
```

#### Почему -15.0f?

Число 15 выбрано так, чтобы "камера света" была достаточно далеко от сцены. Если слишком близко — часть сцены не попадёт в Shadow Map. Если слишком далеко — теряем точность глубины.

#### Projection Matrix (матрица проекции)

Projection Matrix определяет, как 3D координаты преобразуются в 2D координаты текстуры. Есть два типа проекций:

**Перспективная проекция:**

-   Объекты вдали кажутся меньше
-   Используется для точечных источников света (фонарик, лампочка)
-   Лучи света расходятся из одной точки

**Ортографическая проекция:**

-   Размер объектов не зависит от расстояния
-   Используется для направленного света (солнце)
-   Лучи света параллельны

Для направленного света (солнца) мы используем **ортографическую проекцию**, потому что солнце так далеко, что его лучи можно считать параллельными.

```cpp
// Ортографическая проекция
// ortho(left, right, bottom, top, near, far)
veekay::mat4 light_projection = veekay::mat4::ortho(
    -10.0f, 10.0f,   // left, right — ширина области видимости
    -10.0f, 10.0f,   // bottom, top — высота области видимости
    0.1f, 50.0f      // near, far — глубина области видимости
);
```

#### Что означают параметры ortho?

Ортографическая проекция определяет **параллелепипед** (коробку), внутри которого объекты будут видны:

-   `left=-10, right=10` — коробка шириной 20 единиц по оси X
-   `bottom=-10, top=10` — коробка высотой 20 единиц по оси Y
-   `near=0.1, far=50` — глубина от 0.1 до 50 единиц

Наша сцена — это пол 10×10 с кубиками. Область 20×20 с запасом покрывает всё.

#### Итоговая матрица

```cpp
// Перемножаем View и Projection
veekay::mat4 light_space_matrix = light_view * light_projection;

// Сохраняем для использования в shadow pass и fragment shader
global_light_space_matrix = light_space_matrix;
```

Когда мы умножаем координату точки на эту матрицу, получаем:

-   **X, Y** — позиция на "экране света" (координаты в Shadow Map)
-   **Z** — расстояние от источника света (глубина)

---

## Часть 3: Создание текстуры глубины (Shadow Map)

### Что такое текстура глубины?

Обычная текстура хранит цвет (RGB или RGBA). Текстура глубины хранит только одно значение — **глубину** (расстояние от камеры). В OpenGL/Vulkan глубина нормализована от 0.0 (ближайшая плоскость) до 1.0 (дальняя плоскость).

Для Shadow Map нам нужна текстура, которая:

1. Хранит только глубину (без цвета)
2. Может быть целью рендеринга (записывать в неё)
3. Может читаться в шейдерах (сэмплировать из неё)

### Vulkan Image

В Vulkan текстура называется **Image**. Создание Image — это многоэтапный процесс:

```cpp
VkImageCreateInfo image_info{
    .sType = VK_STRUCTURE_TYPE_IMAGE_CREATE_INFO,
```

**`.sType`** — тип структуры. В Vulkan каждая структура начинается с поля sType, чтобы драйвер знал, что это за структура. Это нужно для совместимости между версиями.

```cpp
    .imageType = VK_IMAGE_TYPE_2D,
```

**`.imageType`** — размерность текстуры. Бывает 1D (линия), 2D (плоскость), 3D (объём). Shadow Map — это 2D текстура.

```cpp
    .format = VK_FORMAT_D32_SFLOAT,
```

**`.format`** — формат данных. `D32_SFLOAT` означает:

-   `D` — Depth (глубина)
-   `32` — 32 бита на пиксель
-   `SFLOAT` — Signed Float (число с плавающей запятой)

32-битный float даёт максимальную точность. Можно использовать `D16_UNORM` (16-бит), но будет больше артефактов.

```cpp
    .extent = {shadow_map_size, shadow_map_size, 1},
```

**`.extent`** — размер текстуры в пикселях. У нас 2048×2048×1 (ширина, высота, глубина). Больший размер = более детальные тени, но больше памяти.

```cpp
    .mipLevels = 1,
    .arrayLayers = 1,
```

**`.mipLevels`** — количество mip-уровней (уменьшенных копий текстуры). Для Shadow Map достаточно одного уровня.

**`.arrayLayers`** — для массивов текстур. У нас одна текстура.

```cpp
    .samples = VK_SAMPLE_COUNT_1_BIT,
```

**`.samples`** — количество сэмплов для мультисэмплинга (MSAA). Для Shadow Map используем 1 (без MSAA).

```cpp
    .tiling = VK_IMAGE_TILING_OPTIMAL,
```

**`.tiling`** — как пиксели хранятся в памяти:

-   `OPTIMAL` — оптимальный для GPU порядок (может быть нелинейным)
-   `LINEAR` — линейный порядок (строка за строкой)

OPTIMAL быстрее для рендеринга, но нельзя напрямую читать с CPU.

```cpp
    .usage = VK_IMAGE_USAGE_DEPTH_STENCIL_ATTACHMENT_BIT | VK_IMAGE_USAGE_SAMPLED_BIT,
```

**`.usage`** — как будет использоваться текстура. Это флаги, которые можно комбинировать через `|`:

-   `DEPTH_STENCIL_ATTACHMENT_BIT` — можно использовать как depth attachment (записывать глубину при рендеринге)
-   `SAMPLED_BIT` — можно сэмплировать в шейдерах (читать как текстуру)

Нам нужны оба: сначала записываем в Shadow Pass, потом читаем в Main Pass.

```cpp
    .sharingMode = VK_SHARING_MODE_EXCLUSIVE,
    .initialLayout = VK_IMAGE_LAYOUT_UNDEFINED,
};
```

**`.sharingMode`** — может ли текстура использоваться несколькими очередями GPU одновременно. EXCLUSIVE — только одной очередью.

**`.initialLayout`** — начальное состояние текстуры. UNDEFINED означает "содержимое не определено", что нормально — мы всё равно очистим текстуру перед использованием.

### Выделение памяти GPU

В Vulkan создание Image не выделяет память автоматически. Нужно:

1. Узнать, сколько памяти нужно
2. Найти подходящий тип памяти
3. Выделить память
4. Привязать память к Image

```cpp
// Узнаём требования к памяти
VkMemoryRequirements mem_requirements;
vkGetImageMemoryRequirements(device, shadow_map_image, &mem_requirements);
```

**`VkMemoryRequirements`** содержит:

-   `size` — сколько байт нужно
-   `alignment` — требования к выравниванию
-   `memoryTypeBits` — битовая маска подходящих типов памяти

```cpp
// Получаем информацию о типах памяти GPU
VkPhysicalDeviceMemoryProperties mem_properties;
vkGetPhysicalDeviceMemoryProperties(physical_device, &mem_properties);
```

GPU имеет разные типы памяти:

-   **DEVICE_LOCAL** — память на самом GPU, самая быстрая
-   **HOST_VISIBLE** — память, доступная CPU (для загрузки данных)
-   **HOST_COHERENT** — автоматическая синхронизация между CPU и GPU

Для Shadow Map нам нужна **DEVICE_LOCAL** — мы не будем читать её на CPU, только на GPU.

```cpp
// Ищем подходящий тип памяти
uint32_t memory_type_index = UINT32_MAX;
for (uint32_t i = 0; i < mem_properties.memoryTypeCount; ++i)
{
    // Проверяем, подходит ли этот тип (бит установлен в memoryTypeBits)
    bool type_suitable = (mem_requirements.memoryTypeBits & (1 << i));

    // Проверяем, что это DEVICE_LOCAL память
    bool is_device_local = (mem_properties.memoryTypes[i].propertyFlags
                            & VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT);

    if (type_suitable && is_device_local)
    {
        memory_type_index = i;
        break;
    }
}
```

```cpp
// Выделяем память
VkMemoryAllocateInfo alloc_info{
    .sType = VK_STRUCTURE_TYPE_MEMORY_ALLOCATE_INFO,
    .allocationSize = mem_requirements.size,
    .memoryTypeIndex = memory_type_index,
};
vkAllocateMemory(device, &alloc_info, nullptr, &shadow_map_memory);

// Привязываем память к Image
vkBindImageMemory(device, shadow_map_image, shadow_map_memory, 0);
```

### Image View

**Image View** — это "вид" на Image. Один Image может иметь несколько View с разными интерпретациями. Например, можно создать View на один слой массива текстур.

```cpp
VkImageViewCreateInfo view_info{
    .sType = VK_STRUCTURE_TYPE_IMAGE_VIEW_CREATE_INFO,
    .image = shadow_map_image,        // На какой Image смотрим
    .viewType = VK_IMAGE_VIEW_TYPE_2D, // Тип view (2D текстура)
    .format = shadow_map_format,       // Тот же формат
    .subresourceRange = {
        .aspectMask = VK_IMAGE_ASPECT_DEPTH_BIT, // Только глубина (не stencil)
        .baseMipLevel = 0,    // Начальный mip-уровень
        .levelCount = 1,      // Количество mip-уровней
        .baseArrayLayer = 0,  // Начальный слой
        .layerCount = 1,      // Количество слоёв
    },
};
vkCreateImageView(device, &view_info, nullptr, &shadow_map_view);
```

**`.aspectMask`** — какой "аспект" текстуры представляет View:

-   `COLOR_BIT` — цветовые данные
-   `DEPTH_BIT` — глубина
-   `STENCIL_BIT` — stencil буфер

Наша текстура D32_SFLOAT содержит только глубину, поэтому указываем `DEPTH_BIT`.

---

## Часть 4: Создание Sampler с поддержкой сравнения глубины

### Что такое Sampler?

**Sampler** определяет, **как** читать текстуру в шейдере:

-   Какую фильтрацию использовать (nearest, linear)
-   Что делать за границами текстуры (repeat, clamp, border)
-   Использовать ли mip-mapping

Для Shadow Mapping нам нужен специальный sampler с **функцией сравнения**.

### Функция сравнения (Comparison Function)

Обычный sampler при сэмплировании возвращает значение из текстуры. Sampler с функцией сравнения:

1. Получает **reference value** (значение для сравнения)
2. Сравнивает его со значением из текстуры
3. Возвращает результат сравнения (0.0 или 1.0)

Это идеально для Shadow Mapping: передаём глубину текущего пикселя, sampler сравнивает с глубиной в Shadow Map.

### Создание Sampler

```cpp
VkSamplerCreateInfo sampler_info{
    .sType = VK_STRUCTURE_TYPE_SAMPLER_CREATE_INFO,
```

```cpp
    .magFilter = VK_FILTER_LINEAR,
    .minFilter = VK_FILTER_LINEAR,
```

**`.magFilter`** — фильтрация при увеличении (magnification). Когда один тексель текстуры покрывает несколько пикселей экрана.

**`.minFilter`** — фильтрация при уменьшении (minification). Когда несколько текселей покрывают один пиксель.

-   `NEAREST` — берём ближайший тексель (резкие края)
-   `LINEAR` — интерполируем между соседними текселями (размытие)

Для Shadow Map используем LINEAR, потому что это улучшает PCF фильтрацию — даёт плавные переходы между освещённой и затенённой областями.

```cpp
    .addressModeU = VK_SAMPLER_ADDRESS_MODE_CLAMP_TO_BORDER,
    .addressModeV = VK_SAMPLER_ADDRESS_MODE_CLAMP_TO_BORDER,
    .addressModeW = VK_SAMPLER_ADDRESS_MODE_CLAMP_TO_BORDER,
```

**`.addressMode`** — что делать, когда координаты выходят за пределы [0, 1]:

-   `REPEAT` — повторять текстуру
-   `MIRRORED_REPEAT` — повторять с отражением
-   `CLAMP_TO_EDGE` — использовать крайний пиксель
-   `CLAMP_TO_BORDER` — использовать цвет границы

Для Shadow Map используем `CLAMP_TO_BORDER`. За пределами Shadow Map нет информации о тенях, поэтому считаем эти области освещёнными (border color = white).

```cpp
    .borderColor = VK_BORDER_COLOR_FLOAT_OPAQUE_WHITE,
```

**`.borderColor`** — цвет за пределами текстуры. WHITE (1.0) означает "освещено" — за пределами Shadow Map нет теней.

```cpp
    .compareEnable = VK_TRUE,
    .compareOp = VK_COMPARE_OP_LESS,
```

**`.compareEnable`** — включает функцию сравнения.

**`.compareOp`** — какую операцию сравнения использовать:

-   `LESS` — возвращает 1.0 если значение из текстуры < reference
-   `GREATER` — возвращает 1.0 если значение из текстуры > reference
-   и т.д.

Мы используем `LESS`: если глубина в Shadow Map меньше глубины текущего пикселя, значит что-то ближе к свету — текущий пиксель в тени.

**Почему LESS?** Shadow Map хранит глубину ближайшего объекта к свету. Если текущий пиксель имеет глубину больше (дальше от света), чем записано в Shadow Map — между пикселем и светом есть препятствие.

```cpp
    .mipLodBias = 0.0f,
    .anisotropyEnable = VK_FALSE,
    .maxAnisotropy = 1.0f,
    .minLod = 0.0f,
    .maxLod = 1.0f,
    .unnormalizedCoordinates = VK_FALSE,
};
```

Эти параметры оставляем по умолчанию — mip-mapping и анизотропная фильтрация не нужны для Shadow Map.

---

## Часть 5: Shadow Pass с использованием Dynamic Rendering

### Что такое Dynamic Rendering?

В "классическом" Vulkan для рендеринга нужно:

1. Создать **Render Pass** — описание того, какие attachments используются
2. Создать **Framebuffer** — связать конкретные Image Views с Render Pass
3. Начать Render Pass командой `vkCmdBeginRenderPass`

**Dynamic Rendering** (Vulkan 1.3) упрощает это:

-   Не нужен отдельный Render Pass объект
-   Не нужен Framebuffer
-   Всё настраивается "на лету" при вызове `vkCmdBeginRendering`

Это удобнее для Shadow Pass, потому что не нужно создавать дополнительные объекты.

### Image Layout Transitions

В Vulkan текстуры имеют **layout** — режим использования. Перед изменением режима нужно выполнить **layout transition**. Это синхронизирует доступ к памяти.

```cpp
VkImageMemoryBarrier barrier{
    .sType = VK_STRUCTURE_TYPE_IMAGE_MEMORY_BARRIER,
```

**Image Memory Barrier** — команда, которая:

1. Ожидает завершения предыдущих операций
2. Меняет layout текстуры
3. Гарантирует, что изменения видны следующим операциям

```cpp
    .srcAccessMask = 0,
    .dstAccessMask = VK_ACCESS_DEPTH_STENCIL_ATTACHMENT_WRITE_BIT,
```

**`.srcAccessMask`** — какие операции должны завершиться перед барьером.
**`.dstAccessMask`** — какие операции будут после барьера.

`0` означает "ничего не ждём" (текстура только что создана).
`DEPTH_STENCIL_ATTACHMENT_WRITE_BIT` — будем записывать глубину.

```cpp
    .oldLayout = VK_IMAGE_LAYOUT_UNDEFINED,
    .newLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL,
```

**`.oldLayout`** — текущий layout. `UNDEFINED` означает "содержимое не важно".
**`.newLayout`** — новый layout. `DEPTH_STENCIL_ATTACHMENT_OPTIMAL` — оптимален для записи глубины.

```cpp
    .image = image,
    .subresourceRange = {
        .aspectMask = VK_IMAGE_ASPECT_DEPTH_BIT,
        .baseMipLevel = 0,
        .levelCount = 1,
        .baseArrayLayer = 0,
        .layerCount = 1,
    },
};
```

Указываем, к какому Image и каким его частям применяется барьер.

```cpp
vkCmdPipelineBarrier(cmd,
    VK_PIPELINE_STAGE_TOP_OF_PIPE_BIT,        // После какой стадии ждать
    VK_PIPELINE_STAGE_EARLY_FRAGMENT_TESTS_BIT, // Перед какой стадией синхронизировать
    0,           // Флаги
    0, nullptr,  // Memory barriers
    0, nullptr,  // Buffer memory barriers
    1, &barrier  // Image memory barriers
);
```

**Pipeline Stages** — этапы графического пайплайна:

-   `TOP_OF_PIPE` — самое начало
-   `EARLY_FRAGMENT_TESTS` — тест глубины перед fragment shader
-   `LATE_FRAGMENT_TESTS` — тест глубины после fragment shader
-   и т.д.

Барьер говорит: "До стадии EARLY_FRAGMENT_TESTS убедись, что layout изменён".

### Настройка рендеринга

```cpp
VkRenderingAttachmentInfoKHR depth_attachment{
    .sType = VK_STRUCTURE_TYPE_RENDERING_ATTACHMENT_INFO_KHR,
    .imageView = view,
    .imageLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL,
```

**`VkRenderingAttachmentInfo`** описывает один attachment (цель рендеринга).

```cpp
    .loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR,
    .storeOp = VK_ATTACHMENT_STORE_OP_STORE,
```

**`.loadOp`** — что делать с содержимым в начале рендеринга:

-   `LOAD` — сохранить предыдущее содержимое
-   `CLEAR` — очистить указанным значением
-   `DONT_CARE` — содержимое не важно

**`.storeOp`** — что делать с результатом после рендеринга:

-   `STORE` — сохранить результат
-   `DONT_CARE` — результат не нужен

Мы очищаем Shadow Map в начале (CLEAR) и сохраняем результат (STORE).

```cpp
    .clearValue = {.depthStencil = {1.0f, 0}},
};
```

**`.clearValue`** — значение для очистки. `1.0f` — максимальная глубина (дальше всего от камеры).

Почему 1.0? По умолчанию все пиксели Shadow Map "бесконечно далеко". При рендеринге геометрии ближайшие объекты перезапишут эти значения меньшими.

```cpp
VkRenderingInfoKHR rendering_info{
    .sType = VK_STRUCTURE_TYPE_RENDERING_INFO_KHR,
    .renderArea = {.offset = {0, 0}, .extent = {shadow_map_size, shadow_map_size}},
    .layerCount = 1,
    .colorAttachmentCount = 0,      // НЕТ цветовых attachments!
    .pColorAttachments = nullptr,
    .pDepthAttachment = &depth_attachment,
};
```

Ключевой момент: **`colorAttachmentCount = 0`**. Shadow Pass не рендерит цвет, только глубину. Это быстрее, потому что не выполняется fragment shader для вычисления цвета.

```cpp
vkCmdBeginRenderingKHR(cmd, &rendering_info);
```

Начинаем рендеринг. После этой команды можно рисовать геометрию.

### Рендеринг геометрии

```cpp
// Привязываем shadow pipeline
vkCmdBindPipeline(cmd, VK_PIPELINE_BIND_POINT_GRAPHICS, shadow_pipeline);
```

Shadow pipeline — упрощённый пайплайн без fragment shader (или с минимальным). Его единственная задача — записать глубину.

```cpp
// Передаём Light Space Matrix через Push Constants
vkCmdPushConstants(cmd, shadow_pipeline_layout,
    VK_SHADER_STAGE_VERTEX_BIT,  // Доступно в vertex shader
    0,                            // Смещение
    sizeof(veekay::mat4),         // Размер
    &light_matrix                 // Данные
);
```

**Push Constants** — быстрый способ передать небольшие данные (до 128-256 байт) в шейдер. Быстрее, чем uniform buffer, но ограничен по размеру.

Light Space Matrix передаётся в vertex shader, который преобразует координаты вершин в пространство света.

```cpp
// Рисуем все модели
for (size_t i = 0; i < models.size(); ++i)
{
    // Привязываем буферы вершин и индексов
    vkCmdBindVertexBuffers(cmd, 0, 1, &mesh.vertex_buffer->buffer, &zero_offset);
    vkCmdBindIndexBuffer(cmd, mesh.index_buffer->buffer, 0, VK_INDEX_TYPE_UINT32);

    // Привязываем descriptor set с Model Matrix
    uint32_t offset = i * model_uniforms_alignment;
    vkCmdBindDescriptorSets(...);

    // Рисуем
    vkCmdDrawIndexed(cmd, mesh.indices, 1, 0, 0, 0);
}
```

Рисуем **все** объекты сцены — каждый из них может отбрасывать тень.

```cpp
vkCmdEndRenderingKHR(cmd);
```

Завершаем рендеринг.

### Переход в режим чтения

После рендеринга Shadow Map нужно перевести в режим чтения для использования в Main Pass:

```cpp
barrier.srcAccessMask = VK_ACCESS_DEPTH_STENCIL_ATTACHMENT_WRITE_BIT;
barrier.dstAccessMask = VK_ACCESS_SHADER_READ_BIT;
barrier.oldLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL;
barrier.newLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_READ_ONLY_OPTIMAL;

vkCmdPipelineBarrier(cmd,
    VK_PIPELINE_STAGE_LATE_FRAGMENT_TESTS_BIT,  // После записи глубины
    VK_PIPELINE_STAGE_FRAGMENT_SHADER_BIT,      // Перед чтением в shader
    ...);
```

`DEPTH_STENCIL_READ_ONLY_OPTIMAL` — оптимальный layout для чтения depth текстуры в шейдерах.

---

## Часть 6: Вычисление теней в Fragment Shader

### Передача данных из Vertex Shader

В vertex shader (`shaders/shader.vert`) вычисляем позицию каждой вершины в пространстве света:

```glsl
// Входные данные вершины
layout (location = 0) in vec3 v_position;

// Выходные данные для fragment shader
layout (location = 3) out vec4 f_light_space_pos;

// Light Space Matrix из uniform buffer
layout (set = 0, binding = 0, std140) uniform SceneUniforms {
    // ...
    mat4 light_space_matrix;
};

void main() {
    // Позиция в мировых координатах
    vec4 world_pos = model * vec4(v_position, 1.0);

    // Позиция на экране
    gl_Position = view_projection * world_pos;

    // КЛЮЧЕВОЙ МОМЕНТ: вычисляем позицию в пространстве света
    f_light_space_pos = light_space_matrix * world_pos;
}
```

**Почему это делается в vertex shader?** Потому что достаточно вычислить для каждой вершины — растеризатор автоматически интерполирует значения для каждого фрагмента.

### Функция CalcShadow

В fragment shader (`shaders/shader.frag`) функция CalcShadow определяет, находится ли фрагмент в тени:

```glsl
float CalcShadow(vec4 lightSpacePos, vec3 normal, vec3 lightDir, sampler2DShadow shadowMap) {
```

**Параметры:**

-   `lightSpacePos` — позиция фрагмента в пространстве света (из vertex shader)
-   `normal` — нормаль поверхности
-   `lightDir` — направление к источнику света
-   `shadowMap` — текстура Shadow Map

#### Шаг 1: Perspective Divide

```glsl
    vec3 projCoords = lightSpacePos.xyz / lightSpacePos.w;
```

`lightSpacePos` приходит в **clip space** — после умножения на матрицу проекции. Координата W содержит информацию о глубине (для перспективной проекции). Делим на W, чтобы получить **NDC** (Normalized Device Coordinates).

Для ортографической проекции W = 1.0, поэтому деление ничего не меняет. Но для перспективной проекции (spot light) это важно.

#### Шаг 2: Преобразование координат

```glsl
    projCoords.xy = projCoords.xy * 0.5 + 0.5;
```

В Vulkan NDC:

-   X от -1 (лево) до 1 (право)
-   Y от -1 (низ) до 1 (верх)
-   Z от 0 (near) до 1 (far)

Текстурные координаты:

-   U от 0 до 1
-   V от 0 до 1

Преобразование `* 0.5 + 0.5` переводит [-1, 1] в [0, 1].

#### Шаг 3: Проверка границ

```glsl
    if (projCoords.x < 0.0 || projCoords.x > 1.0 ||
        projCoords.y < 0.0 || projCoords.y > 1.0 ||
        projCoords.z > 1.0) {
        return 1.0; // Вне shadow map = освещено
    }
```

Если фрагмент вне области Shadow Map — у нас нет информации о тени. Считаем такие фрагменты освещёнными (возвращаем 1.0).

#### Шаг 4: Shadow Bias

```glsl
    float bias = max(0.001 * (1.0 - dot(normal, lightDir)), 0.0001);
    float currentDepth = projCoords.z - bias;
```

**Shadow Acne** — артефакт в виде полосок на освещённых поверхностях. Возникает из-за ограниченной точности Shadow Map: поверхность может "затенять сама себя" из-за погрешности.

**Bias** — небольшое смещение глубины "к свету". Это предотвращает самозатенение.

Величина bias зависит от угла поверхности к свету:

-   `dot(normal, lightDir)` — косинус угла между нормалью и направлением света
-   Когда поверхность под углом к свету (dot близок к 0), нужен больший bias
-   Когда поверхность перпендикулярна свету (dot = 1), достаточно минимального bias

#### Шаг 5: PCF (Percentage Closer Filtering)

```glsl
    float shadow = 0.0;
    vec2 texelSize = 1.0 / textureSize(shadowMap, 0);
```

`textureSize` возвращает размер текстуры в пикселях. `texelSize` — размер одного текселя в текстурных координатах.

```glsl
    for (int x = -1; x <= 1; ++x) {
        for (int y = -1; y <= 1; ++y) {
            vec2 offset = vec2(x, y) * texelSize;
            shadow += texture(shadowMap, vec3(projCoords.xy + offset, currentDepth));
        }
    }
    shadow /= 9.0;
```

**PCF** — вместо одного сэмпла берём 9 (сетка 3×3) и усредняем. Это создаёт мягкие края тени.

`texture(shadowMap, vec3(uv, depth))` для `sampler2DShadow`:

-   Сравнивает `depth` со значением в текстуре
-   Возвращает 1.0 если тексель < depth (освещено)
-   Возвращает 0.0 если тексель >= depth (тень)

При LINEAR фильтрации GPU интерполирует результаты сравнения для 4 ближайших текселей, что дополнительно сглаживает тени.

### Применение тени в освещении

```glsl
void main() {
    // ...

    // Вычисляем shadow factor
    vec3 lightDir = normalize(-directional_light.direction);
    float shadow = CalcShadow(f_light_space_pos, norm, lightDir, shadow_map);

    // Ambient — НЕ зависит от теней
    vec3 result = ambient_color * albedo;

    // Directional light — ЗАВИСИТ от теней
    result += CalcDirLight(..., shadow);
}
```

**Почему ambient не зависит от теней?** Ambient имитирует рассеянный свет, который отражается от других поверхностей. Даже в тени есть немного света. Без ambient тени были бы абсолютно чёрными, что нереалистично.

### Функция CalcDirLight

```glsl
vec3 CalcDirLight(DirectionalLight light, vec3 normal, vec3 viewDir,
                  vec3 albedo, float specIntensity, float shadow) {
    vec3 lightDir = normalize(-light.direction);

    // Diffuse (модель Ламберта)
    float diff = max(dot(normal, lightDir), 0.0);

    // Specular (модель Блинна-Фонга)
    vec3 halfwayDir = normalize(lightDir + viewDir);
    float spec = pow(max(dot(normal, halfwayDir), 0.0), shininess);

    vec3 diffuse = light.color * diff * albedo;
    vec3 specular = light.color * spec * specular_color * specIntensity;

    // Умножаем на shadow factor
    return (diffuse + specular) * shadow;
}
```

**`shadow`** — число от 0.0 до 1.0:

-   `1.0` — полностью освещено
-   `0.0` — полностью в тени
-   Промежуточные значения — мягкий край тени (благодаря PCF)

Умножая `(diffuse + specular)` на `shadow`, мы уменьшаем вклад прямого света в затенённых областях.

---

## Часть 7: Модель освещения Блинна-Фонга

### Компоненты освещения

Модель Блинна-Фонга разбивает освещение на три компонента:

**1. Ambient (фоновое освещение)**

```glsl
vec3 ambient = ambient_color * albedo;
```

Имитирует свет, отражённый от других поверхностей. Одинаков везде, не зависит от направления света или нормалей.

**2. Diffuse (рассеянное освещение)**

```glsl
float diff = max(dot(normal, lightDir), 0.0);
vec3 diffuse = light.color * diff * albedo;
```

Модель **Ламберта**: яркость зависит от угла падения света. `dot(normal, lightDir)` — косинус угла между нормалью и направлением света:

-   Перпендикулярно (dot = 1) — максимальная яркость
-   Под углом (0 < dot < 1) — меньше яркость
-   Обратная сторона (dot < 0) — нет освещения

`max(..., 0.0)` отсекает отрицательные значения (обратная сторона).

**3. Specular (зеркальные блики)**

```glsl
vec3 halfwayDir = normalize(lightDir + viewDir);
float spec = pow(max(dot(normal, halfwayDir), 0.0), shininess);
vec3 specular = light.color * spec * specular_color;
```

Модель **Блинна-Фонга** использует **halfway vector** — вектор посередине между направлением к свету и к камере. Если нормаль совпадает с halfway vector — наблюдатель видит идеальное отражение.

`shininess` (блеск) — показатель степени:

-   Большой (256) — маленький, чёткий блик (полированный металл)
-   Маленький (8) — большой, размытый блик (матовая поверхность)

### Почему Блинн-Фонг, а не Фонг?

Оригинальная модель Фонга использует вектор отражения:

```glsl
vec3 reflectDir = reflect(-lightDir, normal);
float spec = pow(max(dot(viewDir, reflectDir), 0.0), shininess);
```

Модель Блинна-Фонга использует halfway vector и даёт:

-   Более корректные результаты при больших углах
-   Немного быструю отсечку (highlight угол до 90°)
-   Лучшее приближение к физически корректному освещению

---

## Заключение

В данной работе я реализовал Shadow Mapping — технику рендеринга теней в реальном времени. Основные этапы:

1. **Light Space Matrix** — вычисление матрицы преобразования в пространство источника света с использованием ортографической проекции для направленного света

2. **Shadow Map** — создание depth-only текстуры формата D32_SFLOAT с флагами DEPTH_STENCIL_ATTACHMENT и SAMPLED

3. **Dynamic Rendering** — использование Vulkan 1.3 API для рендеринга в Shadow Map без создания отдельных Render Pass и Framebuffer объектов

4. **Comparison Sampler** — создание sampler'а с включённой функцией сравнения глубины для аппаратного ускорения PCF

5. **PCF Filtering** — реализация Percentage Closer Filtering с ядром 3×3 для сглаживания краёв теней

6. **Shadow Bias** — динамический bias на основе угла поверхности для предотвращения артефакта shadow acne

7. **Интеграция с Блинном-Фонгом** — применение shadow factor к diffuse и specular компонентам освещения

Все техники работают совместно: модель Блинна-Фонга обеспечивает реалистичное освещение, текстуры добавляют детали материалов, а Shadow Mapping создаёт тени, добавляющие глубину и реализм сцене.
