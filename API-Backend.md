[:arrow_up:Домашняя страница](https://github.com/bd240897/kaspersky-hack/wiki)

# Описание Backend

Backend, реализованный на `Django`, нахоодится в папке `api`.
Ниже представлены возможности нашего API

## Документация к API

### Профиль

#### Создать профиль пользователя
    method: POST
    link: http://127.0.0.1:8000/api/v2/profile/

####  Данные профиля пользователя
    method: GET
    link: http://127.0.0.1:8000/api/v2/profile/

####  Список профилей
    method: GET
    link: http://127.0.0.1:8000/api/v2/profile/list/

####  Редактировать профиль
    method: POST
    link: http://127.0.0.1:8000/api/v2/profile/

### Профиль питомца

#### Добавление питомца
    method: POST
    link: http://127.0.0.1:8000/api/v2/pet/

####  Данные о питомце
    method: GET
    link: http://127.0.0.1:8000/api/v2/pet/

####  Список моих питомцев
    method: GET
    link: http://127.0.0.1:8000/api/v2/pet/list/

### Обработка фотографий

#### Создать запрос с фотографией
    method: POST
    link: http://127.0.0.1:8000/api/v2/request/photo/

#### Отправить фотографию (url) на фильтр
    method: POST
    link: http://127.0.0.1:8000/api/v2/request/photo/filter/

#### Отправить фотографию (url) на предсказатель
    method: POST
    link: http://127.0.0.1:8000/api/v2/request/photo/predictor/

#### Информация о запросе
    method: GET
    link: http://127.0.0.1:8000/api/v2/request/photo/

### Микросервисы?

[:arrow_up:Домашняя страница](https://github.com/bd240897/kaspersky-hack/wiki)