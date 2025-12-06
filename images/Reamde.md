# Лабораторная работа: Docker и Docker Compose

Отчет по выполнению лабораторной работы с пошаговым описанием действий и местами для скриншотов.

---

## Задача 1. Установка Docker и Docker Compose, создание кастомного образа Nginx

### Шаг 1. Установка Docker и Docker Compose

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
docker --version
docker compose version
```

<img src="dockerVers.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

### Шаг 2. Настройка зеркал Docker (если Docker Hub недоступен)
---
Создание файла /etc/docker/daemon.json:

Не сделал, потому что все работало и без этого.

---
### Шаг 3. Регистрация и создание репозитория на Docker Hub

    Зарегистрировался на https://hub.docker.com

    Создал публичный репозиторий с именем custom-nginx.

<img src="Repa.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

---
### Шаг 4. Скачивание образа Nginx
```
docker pull nginx:1.21.1
docker images
```
