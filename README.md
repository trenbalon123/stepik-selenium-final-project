# Финальный проект по автоматизации тестирования (Selenium + PyTest)

Проект реализует автотесты для интернет-магазина `http://selenium1py.pythonanywhere.com/` по паттерну Page Object.

## Установка зависимостей

```bash
pip install -r requirements.txt
```

## Запуск тестов для рецензирования

```bash
pytest -v --tb=line --language=en -m need_review
```

## Запуск всех тестов

```bash
pytest -v --tb=line --language=en
```

Поддерживаются параметры `--language` (по умолчанию `en`) и `--browser_name` (`chrome` или `firefox`, по умолчанию `chrome`).
