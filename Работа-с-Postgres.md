### Работа с Postgres

Для того, чтобы работать с базой данных PostgreSQL необходимо установить пакет по ссылке:
[https://www.postgresql.org/download/](https://www.postgresql.org/download/)
Необходимо установить версию 14.6

После установки пакетов, в PGAdmin задать пароль и создать базу данных. 
Для работы с Pycharm следовать инструкцией ниже:
[https://youtu.be/ArYKpzZOAv0](https://youtu.be/ArYKpzZOAv0)

* Команда для установки postgres в виртуальной среде:
 pip install postgres      

* Установите также пакет psycopg2, который позволит нам использовать нашу базу данных Postgres:
 pip install Django psycopg2

В нижней части файла вы увидите раздел DATABASES, который выглядит следующим образом:

`DATABASES = {`

    `'default': {`
            `'ENGINE': 'django.db.backends.sqlite3',`
            `'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),`
    `}`
`}`

В настоящее время по умолчанию используется БД SQLite. Нужно изменить это, чтобы он использовал PostgreSQL.

Во-первых, измените движок, чтобы он использовал адаптер postgresql вместо sqlite3. В качестве NAME укажите имя вашей базы данных (в данном примере она называется myproject). Также вам необходимо добавить учетные данные. Укажите имя пользователя, пароль и хост для подключения. Параметр port оставьте пустым, чтобы использовать значение по умолчанию:

`DATABASES = {`

    `'default': {`

        `'ENGINE': 'django.db.backends.postgresql',`

        `'NAME': 'myproject',`
        `'USER': 'myprojectuser',`
        `'PASSWORD': 'password',`
        `'HOST': 'localhost',`
        `'PORT': '',`
    `}`
`}`

При установке пакетов на новой машине:
`pip install -r requirements.txt`

После этого применить миграции
`python manage.py migrate `     

Затем применить миграции для созданию таблиц и полей
 `python manage.py makemigrations accounts`
 `python manage.py migrate accounts   `    



# Дополнительные ссылки
## Установка posgresql и установка pgAdmin:
https://www.youtube.com/watch?v=kWUW3sMK0Mk
### Ссылка на док. из видео с командами:
https://www.pgadmin.org/download/pgadmin-4-apt/
## Устранение ошибки при установке psycopg2:
https://bobbyhadz.com/blog/python-failed-building-wheel-for-psycopg2




