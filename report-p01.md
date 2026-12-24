## Карточка рабочей среды

- Учебный псевдоним: studentNur
- Ссылка на свой репозиторий: https://github.com/nurbol1209/cloudtasks-studentNur
- Дата проверки: 2026-12-24
- Текущий каталог (pwd): /workspaces/cloudtasks-studentNur
- Python: Python 3.12.11
- pip: pip 25.0.1 from /usr/local/lib/python3.12/site-packages/pip (python 3.12)
- Git: git version 2.50.1
- Результат python -m pip check: No broken requirements found.

## Проверенные маршруты
- / — фактический ответ и назначение: {"service":"CloudTasks","version":"0.1.0"}; корневой маршрут для проверки базового отклика сервиса.
- /health — фактический ответ и назначение: {"status":"ok"} (HTTP 200); проверка готовности/живучести приложения.
- /docs — проверенная операция, код и тело ответа: GET /health через Try it out → Execute, код 200, тело {"status":"ok"}.

## Два адреса
Почему адрес из Ports отличается от 127.0.0.1 в терминале:
127.0.0.1 (loopback) указывает на локальный интерфейс внутри самого контейнера Codespace и подходит для curl в его терминале. Проброшенный URL из панели Ports (Private) ведёт через HTTPS-прокси GitHub Codespaces к порту 8000 контейнера из браузера с проверкой авторизации GitHub.

## Повторный запуск
- Что сделал для остановки и запуска сервера: остановил процесс Uvicorn в терминале нажатием Ctrl+C, затем повторно запустил командой `python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload`.
- Ответ /health после повторного запуска: {"status":"ok"}

## Подтверждения
Приложены снимки /health и /docs; на них виден результат проверки.
