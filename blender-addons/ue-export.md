# Экспорт в Unreal Engine 5

**Статус:** предложение, не проверено на тестовой модели

- Формат: FBX в папку export/
- Перед экспортом: Apply Scale и Rotation, pivot в основании модели
- Blender считает в метрах, UE в сантиметрах: проверить размер на кубе 1 м (в UE должно быть 100)
- Normal map из Blender в формате OpenGL, в UE включить Flip Green Channel
