# CHANGELOG

## 2026-12-12 (ноутбук): Blender MCP и экспорт в UE
- Подключён официальный Blender MCP (Blender Lab): [.mcp.json](.mcp.json) только для этого проекта, работает.
  Руками: расширение MCP 1.0.3 в Blender 5.3 (Auto Start, localhost:9876), `uv` через winget.
- Скиллы проекта: [blender-mcp](.claude/skills/blender-mcp/SKILL.md), [blender-to-ue-export](.claude/skills/blender-to-ue-export/SKILL.md).
- Решение: единицы Blender вариант A (Unit Scale 1.0, отображение в см): [ue-export.md](blender-addons/ue-export.md).
- `.gitignore`: вместо всего `projects/` игнорируется только `projects/**/data/`.
- Изучен план города-острова для FurnitureHouse. Решения: вокзал Нурлы Жол на правом берегу (план верен),
  импорт OSM через BlenderGIS (обязательно CRS UTM 42N, не Web Mercator), данные города в `projects/furniturehouse/city/`.
- Аддон ретопологии отложен.
- Правило: один аддон / плагин — одна папка (AGENTS.md). retopo-addon.md → blender-addons/retopo/README.md.

## Старт
- Создана структура проекта.
