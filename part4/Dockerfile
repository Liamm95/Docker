FROM debian:latest

# Устанавливаем пакеты
RUN apt update && apt install -y \
	gcc \
	libfcgi-dev \
	spawn-fcgi \
	fcgiwrap \
	nginx \
	&& rm -rf /var/lib/apt/lists/*

# Создаём рабочую директорию
RUN mkdir -p /app/src
WORKDIR /app/src

# Копируем исходники и nginx.conf
COPY ../server/hello.c ./hello.c
COPY ../nginx/nginx.conf /etc/nginx/nginx.conf
RUN cp /etc/nginx/fastcgi_params /etc/nginx/fastcgi_params.backup

# Собираем FastCGI сервер
RUN gcc hello.c -lfcgi -o /app/hello

# Запускаем и nginx и FastCGI
CMD spawn-fcgi -p 8080 /app/hello && nginx -g "daemon off;"