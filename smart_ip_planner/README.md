# Smart IP Planner

[Обзор и примеры](../README.ru.md) · [English overview](../README.md)

Тема учебного проекта — «Компьютерлік желідегі IP-адрестерді автоматты жоспарлау және бөлу құралын жасау».

## Из чего состоит приложение

- [streamlit_app.py](streamlit_app.py) запускает `main()` из [app.py](app.py). Приложение открывает первый из трёх [демопроектов](data/demo_projects.json).
- [core](core/) рассчитывает размеры блоков и распределяет адреса по VLSM или FLSM. Диагностика проверяет план по правилам NET-001–NET-010. Для исправлений можно предварительно просмотреть расширение базовой сети или добавление подразделения с сохранением существующих адресов.
- [ui](ui/) связывает редактор подразделений, диагностику, аналитику и моделирование роста.
- [services](services/) отвечает за SQLite, импорт и экспорт JSON, отчёты CSV и Excel, а также текст конфигурации Cisco. Перед применением конфигурации проверьте её вручную.

## Локальная разработка

Выполните из корня репозитория с Python 3.12.

```bash
cd smart_ip_planner
python -m venv .venv
```

В macOS или Linux активируйте окружение командой `source .venv/bin/activate`. В Windows PowerShell используйте `.venv\Scripts\Activate.ps1`.

```bash
python -m pip install -r requirements.txt
python -m streamlit run streamlit_app.py
```

Для запуска [приёмочных тестов](tests/test_acceptance.py) выполните `python -m pytest -v` в этой же папке. Набор охватывает расчёт масок, заполнение пула, рост, диагностику, сохранение проектов и экспорт.

## Развёртывание

В Streamlit Community Cloud путь отсчитывается от корня репозитория. Укажите `ayobkz/smart-ip-planner`, ветку `main` и `smart_ip_planner/streamlit_app.py`. Зависимости перечислены рядом с точкой входа в [requirements.txt](requirements.txt). Поле Secrets можно оставить пустым.

По умолчанию SQLite использует `data/projects.db`. Если каталог недоступен для записи, приложение использует временную папку. Путь к базе можно переопределить переменной окружения `SMART_IP_PLANNER_DB`.
