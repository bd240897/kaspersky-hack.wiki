[:arrow_up:Домашняя страница](https://github.com/bd240897/kaspersky-hack/wiki)

Для того что бы узнать о возможностях приложения, можно воспользоваться одним из нижеприведенных методов: видео презентация проекта, работающее веб приложение, а так же, локальная установка приложения

# Оглавление
1. [Видео Демо](#Видео Демо)
2. [Развёртывание решения](#Развёртывание решения)
3. [Доступ к уже запущенному приложению](#Доступ к уже запущенному приложению)

# Видео Демо:
:point_up_2: Clickable :point_up_2:

[![Тут текст](https://drive.google.com/thumbnail?id=1iIsLfswMvU-DMyhAdflM3a4SSJSh7kl8)](https://drive.google.com/file/d/18PhMVwFXAD9kM6L-CI3JkRsXEP9D4qtu/view?usp=share_link)

# Развёртывание решения

Для удобства запуска приложения на разных платформах был использован `docker`. В папке `frontend` есть `dockerfile` который описывает состояние контейнера. Созданный контейнер будет отправлен и развернут на удаленном сервере

## 1. Установка Docker (Ubuntu 20.04) 
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04-ru

    sudo apt update
    sudo apt install apt-transport-https ca-certificates curl software-properties-common
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
    sudo apt update
    apt-cache policy docker-ce
    sudo apt install docker-ce
    sudo systemctl status docker // status

## 2. Установка Docker-compose (Ubuntu 20.04)
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04-ru

    sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    sudo chmod +x /usr/local/bin/docker-compose
    docker-compose --version // status


## 3. Запуск через Docker-compose
https://webdevblog.ru/kak-ispolzovat-django-postgresql-i-docker/

    git clone https://github.com/bd240897/kaspersky-hack
    cd kaspersky-hack/
    docker-compose -f docker-compose.yml up --build

После проделанных выше действий, протестировать локально можно по ссылке:

    http://localhost:8080/ (доступен при создании локального проекта)

# Доступ к уже запущенному приложению

Протестировать уже запущенный сайт можно по ссылке:

    http://win-plus-ners.ru/ (доступен на момент предоставления решения)

Админы:
- Логин: "amid", Пароль: "1"

Пользователи:
- Логин: "user1", Пароль: "1234qwerS+"

[:arrow_up:Домашняя страница](https://github.com/bd240897/kaspersky-hack/wiki)

