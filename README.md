# print-demo — образцы печатной продукции

Набор демо-образцов вёрстки под типографию: блокноты, сценарии, сверка макетов.

**Онлайн:** https://deryabin-print.surge.sh (резерв: https://Vyacheslav-Derybin.github.io/print-demo/)

## Содержимое

| Раздел | Что |
|---|---|
| `bloknot/` | обложки, развороты, титулы блокнота |
| `scenario/` | сценарии использования, постеры |
| `sverka/` | макеты сверки |

## Запуск

```powershell
python -m http.server 8091 --directory C:\SuperAgent\print-demo
```

## Технологии

HTML + CSS + чистая статика. Деплой на Surge (CNAME `deryabin-print.surge.sh`) и GitHub Pages.
