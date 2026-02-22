FROM debian:bullseye-slim

# Создаём пользователя non-root
RUN useradd -m -s /bin/bash appuser

# Устанавливаем пакеты
RUN apt update && apt install -y \
	gcc \
	libfcgi-dev \
	spawn-fcgi \
	fcgiwrap \
	nginx \
	&& rm -rf /var/lib/apt/lists/*

# Создаём рабочую директорию
RUN mkdir -p /app/src \
	&& chown -R appuser:appuser /app
WORKDIR /app/src

# Копируем исходники и nginx.conf
COPY ../server/hello.c ./hello.c
COPY ../nginx/nginx.conf /etc/nginx/nginx.conf
RUN cp /etc/nginx/fastcgi_params /etc/nginx/fastcgi_params.backup

RUN chmod u-s /usr/bin/gpasswd \
	&& chmod u-s /usr/bin/newgrp \
	&& chmod u-s /bin/su \
	&& chmod u-s /bin/mount \
	&& chmod u-s /bin/umount \
	&& chmod u-s /usr/bin/chsh \
	&& chmod u-s /usr/bin/chfn \
	&& chmod 255 /usr/bin/expiry \
	&& chmod 255 /sbin/unix_chkpwd \
	&& chmod 255 /usr/bin/chage \
	&& chmod 755 /usr/bin/passwd

# Собираем FastCGI сервер
USER appuser
RUN gcc hello.c -lfcgi -o /app/hello

# HEALTHCHECK для проверки сервера
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s \
	CMD curl -f http://localhost:8080/ || exit 1

# Запускаем и nginx и FastCGI
CMD spawn-fcgi -p 8080 /app/hello && nginx -g "daemon off;"