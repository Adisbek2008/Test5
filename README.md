# Blog API Project

## Описание
Простой REST API для блога на Django + Django REST Framework. Позволяет создавать пользователей, посты и комментарии. Авторизация через токены JWT.

## Технологии
- Python 3.10
- Django 5.2.5
- Django REST Framework
- PostgreSQL
- Docker (опционально)

## Установка и запуск

### Через Docker
1. Клонируйте репозиторий:
```bash
git clone <URL-репозитория>
cd blog_api
Постройте и запустите контейнеры:

bash
Копировать
Редактировать
docker compose up --build
Выполните миграции:

bash
Копировать
Редактировать
docker compose exec web python manage.py migrate
Создайте суперпользователя:

bash
Копировать
Редактировать
docker compose exec web python manage.py createsuperuser
Доступ к админке: http://localhost:8000/admin/
API доступен: http://localhost:8000/api/v1/

Без Docker
Клонируйте репозиторий:

bash
Копировать
Редактировать
git clone <URL-репозитория>
cd blog_api
Создайте и активируйте виртуальное окружение:

bash
Копировать
Редактировать
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows
Установите зависимости:

bash
Копировать
Редактировать
pip install -r requirements.txt
Настройте PostgreSQL и обновите settings.py:

python
Копировать
Редактировать
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'blog_db',
        'USER': 'postgres',
        'PASSWORD': 'password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
Выполните миграции:

bash
Копировать
Редактировать
python manage.py migrate
Создайте суперпользователя:

bash
Копировать
Редактировать
python manage.py createsuperuser
Запустите сервер:

bash
Копировать
Редактировать
python manage.py runserver
Доступ к админке: http://127.0.0.1:8000/admin/
API доступен: http://127.0.0.1:8000/api/v1/

Получение токена JWT
Отправьте POST-запрос на /api/token/ с телом:

json
Копировать
Редактировать
{
    "username": "ваш_логин",
    "password": "ваш_пароль"
}
В ответ получите токены:

json
Копировать
Редактировать
{
    "refresh": "refresh_token",
    "access": "access_token"
}
Используйте access_token в заголовке:

makefile
Копировать
Редактировать
Authorization: Bearer <access_token>
Примеры API-запросов
Получение всех постов:

bash
Копировать
Редактировать
GET /api/v1/posts/
Authorization: Bearer <access_token>
Создание поста:

bash
Копировать
Редактировать
POST /api/v1/posts/
Authorization: Bearer <access_token>
Body:
{
    "title": "Новый пост",
    "content": "Содержание поста"
}
Редактирование своего поста:

bash
Копировать
Редактировать
PUT /api/v1/posts/<id>/
Authorization: Bearer <access_token>
Body:
{
    "title": "Обновленный заголовок",
    "content": "Обновленное содержание"
}
Удаление своего поста:

bash
Копировать
Редактировать
DELETE /api/v1/posts/<id>/
Authorization: Bearer <access_token>