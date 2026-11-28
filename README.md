# Uptime Check

**[Попробовать демо](https://mainstarkov.github.io/portfolio/play/?project=uptime-check)**

Проверяет HTTP-доступность нескольких сайтов и выводит время ответа для каждого адреса.

[Открыть демо](https://mainstarkov.github.io/uptime-check/)

## Возможности

- Принимает один или несколько URL.
- Поддерживает вывод JSON через `--json`.
- Позволяет задать тайм-аут в секундах через `--timeout`.

## Скачать и запустить

**Требования.** Python 3.10+. Внешние пакеты не требуются. Для проверки адресов нужен доступ к сети.

Скачайте [ZIP исходников](https://github.com/mainstarkov/uptime-check/archive/refs/heads/main.zip) и откройте папку `uptime-check-main` **или** клонируйте репозиторий:

```sh
git clone https://github.com/mainstarkov/uptime-check.git
cd uptime-check
```

Выполните в этой папке:

```sh
python3 uptime_check.py https://example.com --timeout 5 --json
```

В Windows PowerShell замените `python3` на `py -3`, если используете стандартный установщик Python.

Команды выполняются в терминале. Проект не запускает HTTP-сервер.

## Проверить работу

В JSON появится результат для указанного сайта. Если запрос завершается ошибкой, её видно рядом с адресом.

## Как устроено

`uptime_check.py` отправляет HTTP-запросы и форматирует результаты.
