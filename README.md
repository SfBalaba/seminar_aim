# Aim: демо трекинга ML-экспериментов

Учебный пример для семинара по [Aim](https://github.com/aimhubio/aim). Aim — open-source трекер экспериментов: он записывает параметры, метрики и объекты каждого запуска и даёт веб-интерфейс и Python-запросы для их сравнения.

Весь сценарий собран в одном ноутбуке: [examples/aim_quickstart_tour.ipynb](examples/aim_quickstart_tour.ipynb). В нём маленькая нейросеть (MLP на numpy) учится распознавать цифры из `sklearn.datasets.load_digits`. Три запуска отличаются только learning rate, и их сравнивают в Aim. Датасет встроен в scikit-learn, скачивать ничего не нужно. Вычисления занимают около 20 секунд.

## Что показывает ноутбук

| Пункт задания | Раздел ноутбука |
|---|---|
| Структура run и хранение данных | 1. Основные понятия, 6. Как Aim хранит данные |
| Параметры и метрики трёх запусков | 3. Функция обучения, 4. Три запуска |
| Тег и изображение или артефакт | 3 (`Image`, `log_artifact`), 7 (тег `best`) |
| Сравнение запусков и поиск лучшего запросом | 7. Сравнение запусков и выбор лучшего |
| Сильные и слабые стороны относительно MLflow | 9. Aim и MLflow |

Дополнительно ноутбук показывает:
- распределения весов и градиентов по слоям;
- вывод терминала и структурированные логи;
- потребление CPU, RAM и GPU;
- синтетические примеры всех типов данных: `Distribution`, `Image`, `Figure`, `Audio`, `Text`.

## Требования

- [uv](https://docs.astral.sh/uv/).
- **Python 3.12.** Версия зафиксирована в `.python-version`; если её нет в системе, uv скачает её сам. Python 3.13 не подходит, подробности в разделе «Частые проблемы».
- Интернет нужен только для установки пакетов.

## Установка и запуск

```bash
uv sync
uv run jupyter lab examples/aim_quickstart_tour.ipynb
```

`uv sync` создаёт `.venv` и ставит в него зависимости проекта и dev-группу: JupyterLab и `ipykernel`. В ноутбуке уже указано ядро **Python 3**, то есть `.venv` проекта. Остаётся выполнить все ячейки: *Run → Run All Cells*.

В VS Code откройте ноутбук и выберите ядро `.venv/bin/python`.

Проверить, что ноутбук выполняется целиком, можно и без браузера:

```bash
uv run jupyter nbconvert --to notebook --execute examples/aim_quickstart_tour.ipynb --output-dir /tmp/aim_check
```

## Aim UI

Ноутбук сам поднимает интерфейс на <http://127.0.0.1:43801> (ячейка `%aim up` в разделе 8). Из терминала, из корня проекта:

```bash
uv run aim up --port 43801
```

Порт 43801 выбран, чтобы не конфликтовать с другим `aim up` на порту по умолчанию 43800.

## Что создаётся при запуске

| Папка | Что в ней |
|---|---|
| `.aim/` | репозиторий Aim: данные запусков в RocksDB, имена и теги в SQLite |
| `aim_artifacts/` | файлы-артефакты, по файлу `weights.npz` на каждый запуск |

Обе папки в `.gitignore`. Ячейка «4. Три запуска» удаляет их и создаёт заново, чтобы демо всегда начиналось с чистого репозитория. Не запускайте её, пока открыт `aim up`.

## Частые проблемы

| Симптом | Причина и решение |
|---|---|
| `TypeError: Descriptors cannot be created directly` | На Python 3.13 у новых версий Aim нет сборок (`aimrocks`), и uv молча ставит старый aim 2.7.4, несовместимый с новым protobuf. Нужен Python 3.12: `uv python pin 3.12 && uv sync`. |
| `ModuleNotFoundError: No module named 'pkg_resources'` | В setuptools 81 и новее `pkg_resources` удалён, а Aim его использует. В зависимостях уже стоит `setuptools<81`. |
| `OSError: inotify watch limit reached` при `aim up` | Кончился системный лимит inotify (его занимают VS Code и другие программы): `sudo sysctl fs.inotify.max_user_instances=1024 fs.inotify.max_user_watches=524288` |
| Запросы из Python не видят новые запуски | Индекс обновляет фоновый процесс `aim up`. Без него индекс нужно пересобрать: в ноутбуке это делает `repo._recreate_index()`, из терминала — `uv run aim storage reindex`. |
| Порт занят | Уже запущен другой `aim up`: остановите его или укажите другой `--port`. |

## Полезные команды

```bash
uv run aim up --port 43801      # интерфейс
uv run aim runs ls              # список запусков
uv run aim runs rm <hash>       # удалить запуск
uv run aim storage reindex      # пересобрать индекс
```

## Ссылки

- Документация Aim: <https://aimstack.readthedocs.io/en/latest/>
- Как Aim хранит данные: <https://aimstack.readthedocs.io/en/latest/understanding/data_storage.html>
- Основные понятия: <https://aimstack.readthedocs.io/en/latest/understanding/concepts.html>
- Артефакты: <https://aimstack.readthedocs.io/en/latest/using/artifacts.html>
- Репозиторий и сравнение с MLflow: <https://github.com/aimhubio/aim>
