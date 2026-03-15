# Как связать HTML форму с Python (полный гайд)
Часть 1: Настройка Python в VS Code
1. Установите Python
Скачайте Python с [python.org](https://www.python.org/downloads/)

При установке обязательно отметьте "Add Python to PATH"

2. Установите расширения для VS Code
Откройте VS Code и установите:

Python (от Microsoft)

Pylance (от Microsoft)

3. Проверьте установку
bash
# В терминале VS Code (Ctrl + `)

```
python --version
# или
python3 --version
```

Часть 2: Создание бэкенда на Python
Простой сервер на Flask (рекомендуется для начала)
1. Установите Flask

```
pip install flask
 # или
pip3 install flask
```

2. Скачайте файлы
3.  Структура проекта в VS Code
your_project/
│
├── app.py                 # Главный файл Python
├── requirements.txt      # Зависимости Python
│
└── templates/            # Папка для HTML шаблонов
    └── register.html     # Ваша форма регистрации

Часть 3: Как запустить
1. Откройте терминал в VS Code (Ctrl + `)
2. Создайте файл с зависимостями requirements.txt:

flask
flask-cors

3. Установите зависимости:
bash:

```
pip install -r requirements.txt
```

4. Запустите Python сервер:

```
python app.py
# или
python3 app.py
```

5. Откройте браузер и перейдите по адресу:

http://localhost:5000

Часть 4: Проверка работы
В консоли Python вы увидите:

```
Running on http://127.0.0.1:5000
Restarting with stat
Debugger is active!
Новый пользователь: testuser, test@email.com
```

Если что-то не работает:
Проверьте, запущен ли Python сервер

```
# В новом терминале
curl http://localhost:5000
# Должен вернуть HTML страницу
```





