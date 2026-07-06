# Спецификация проекта "Библиотека книг"

## Сущности
- **Author**: id, name, bio
- **Genre**: id, name
- **Book**: id, title, description, publication_year, author_id (FK), genre_id (FK)

## Требуемые эндпоинты
- POST /books/ — добавить книгу
- GET /books/ — список книг (фильтр по автору, жанру, году)
- GET /books/{id} — детали книги
- PUT /books/{id} — обновить книгу
- DELETE /books/{id} — удалить книгу
- GET /authors/ — список авторов
- GET /genres/ — список жанров