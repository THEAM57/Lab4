# Отчёт по лабораторной работе №4

## Ход работы

### Создание Dockerfile

Создадим файл Dockerfile и впишем туда следующий текст:

```dockerfile
FROM ubuntu:latest

RUN apt-get update && apt-get install -y cowsay fortune inetutils-ping aafire

CMD ["/usr/bin/aafire"]
```

### Сборка образа

Выполнена сборка образа с тегом aafire-ping:

```dockerfile
docker build -t aafire-ping .
```

### Запуск контейнера с aafire

Запущен контейнер в интерактивном режиме для демонстрации работы aafire:

```dockerfile
docker run -it --name container1 aafire-ping
```

В результате получаем огонь в терминале:
![](1.png)

### Создадим пользовательскую сеть

```dockerfile
docker network create myNetwork
```

### Запуск двух контейнеров

Запустим контейнеры:

```dockerfile
docker run -it --name container1 aafire-ping
```
```dockerfile
docker run -it --name container2 aafire-ping
```
Подключим к сети:
```dockerfile
docker network connect myNetwork container1
docker network connect myNetwork container2
```

### Проверка сети между контейнерами

Первый контейнер:

```dockerfile
ping 172.18.0.3
```
![](C1.png)

Второй контейнер:
```dockerfile
ping 172.18.0.2
```
![](C2.png)

### Запуск двух контейнеров

- Установлен Docker и освоены базовые команды для работы с контейнерами.
- Создан собственный Docker-образ на основе Ubuntu.
- Запущены контейнеры в фоновом режиме, продемонстрирована работа графического приложения aafire внутри контейнера.
- Создана изолированная пользовательская сеть в Docker и подключены к ней два контейнера.
- Успешно проверена сетевая связность между контейнерами с помощью утилиты ping.