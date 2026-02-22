## Part 1. Готовый докер

+ Загрузка образа nginx: docker pull nginx

+ Размер контейнера: 1.09кБ

+ Список замапленных портов: отсутствуют

+ IP контейнера: 172.17.0.2

+ Вызовы и выводы всех использованных команд:

![](images/Part1_1.png)
![](images/Part1_2.png)

+ Cтартовая страница nginx по адресу localhost:8080

![](images/Part1_3.png)

## Part 2. Операции с контейнером

+ Чтение, создание, копирование конфигурационного файла nginx.conf:

![](images/Part2_1.png)

+ nginx.conf:

![](images/Part2_2.png)

+ Результат localhost:8080/status:

![](images/Part2_3.png)

+ Экспортир контейнера в файл container.tar через команду export:

![](images/Part2_4.png)

+ Удаление, импорт и запуск контейнера:

![](images/Part2_5.png)

+ Результат:

![](images/Part2_6.png)

## Part 3. Мини веб-сервер

+ nginx.conf:

![](images/Part3_1.png)

+ Мини веб-сервер:

![](images/Part3_2.png)

+ Результат:

![](images/Part3_3.png)

## Part 4. Свой докер

+ Добавлен Dockerfile.

+ Сборка докер образа: docker build -f part4/Dockerfile -t myfastcgi:1.0 .

+ Запуск докера: docker run -d -p 81:80 -v $(pwd)/nginx/nginx.conf:/etc/nginx/nginx.conf myfastcgi:1.0

![](images/Part4_1.png)

+ Добавлен /status в nginx.conf

![](images/Part4_2.png)

## Part 5. Dockle

+ Установка Dockle в Линуксе: 
```bash
VERSION=$(
 curl --silent "https://api.github.com/repos/goodwithtech/dockle/releases/latest" | \
 grep '"tag_name":' | \
 sed -E 's/.*"v([^"]+)".*/\1/' \
) && curl -L -o dockle.deb https://github.com/goodwithtech/dockle/releases/download/v${VERSION}/dockle_${VERSION}_Linux-64bit.deb
sudo dpkg -i dockle.deb && rm dockle.deb
```

+ Проверка локального докера: dockle myfastcgi:1.0

![](images/Part5_1.png)

+ Исправление предупреждения CIS-DI-0005: export DOCKER_CONTENT_TRUST=1. В этом случае, при docker pull/docker build, Dockle будет проверять подписи образов.

+ Исправление остальных предупреждений:

![](images/Part5_2.png)

+ Результат:

![](images/Part5_3.png)

## Part 5. Базовый Docker Compose

+ Для запуска базового Docker Compose созданы следующие файлы: docker-compose.yml, Dockerfile и nginx.conf.

+ Команды:

```bash
docker build -f part6/Dockerfile -t myfastcgi:1.0 .
docker-compose -f part6/docker-compose.yml up -d
docker-compose -f part6/docker-compose.yml ps
docker-compose -f part6/docker-compose.yml stop
```

+ Результат:

![](images/Part6_1.png)