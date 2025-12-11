# ⚙️ Настройки VS Code

Сводные рекомендации по настройке VS Code для проектов в этом справочнике. Используйте эти примеры как основу и адаптируйте под свои нужды.

## 📑 Содержание
- Общие рекомендации
- Поиск и исключения
- Горячие клавиши (фрагменты)
- Связанные расширения

## Общие рекомендации

```json
{
  "editor.tabSize": 2,
  "files.exclude": {
    "**/.git": true,
    "**/node_modules": true,
    "**/dist": true,
    "**/build": true
  }
}
```

## Поиск и исключения

```json
{
  "search.exclude": {
    "**/node_modules": true,
    "**/.git": true,
    "**/dist": true,
    "**/build": true,
    "**/coverage": true
  },
  "search.useIgnoreFiles": true,
  "search.useGlobalIgnoreFiles": true
}
```

## Горячие клавиши (фрагменты)

```json
[
  {
    "key": "cmd+shift+f",
    "command": "stormSearch.openSearch",
    "when": "!inQuickOpen"
  }
]
```

## Связанные расширения

- См. `tools-and-utils/vscode/extensions/README.md` — индекс расширений
- См. `tools-and-utils/vscode/extensions/storm-search.md` — подробная документация Storm Search

---

**Последнее обновление:** 2025-12-11
