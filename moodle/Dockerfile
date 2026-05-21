# syntax=docker/dockerfile:1
FROM moodlehq/moodle-php-apache:8.3

ARG MOODLE_BRANCH=MOODLE_502_STABLE

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       curl \
       ca-certificates \
       git \
       supervisor \
       cron \
    && rm -rf /var/lib/apt/lists/*

RUN git clone --depth 1 --branch ${MOODLE_BRANCH} \
    https://github.com/moodle/moodle.git /var/www/html

ENV APACHE_DOCUMENT_ROOT=/var/www/html/public

RUN mkdir -p /var/moodledata /var/log/supervisor \
    && chown -R www-data:www-data /var/moodledata

COPY <<EOF /usr/local/etc/php/conf.d/zz-production.ini
memory_limit = 256M
upload_max_filesize = 100M
post_max_size = 110M
max_input_vars = 5000
max_execution_time = 300

[opcache]
opcache.enable = 1
opcache.memory_consumption = 128
opcache.max_accelerated_files = 10000
opcache.validate_timestamps = 0
EOF

COPY <<EOF /etc/supervisor/conf.d/supervisord.conf
[supervisord]
nodaemon=true
logfile=/var/log/supervisor/supervisord.log
pidfile=/var/run/supervisord.pid
childlogdir=/var/log/supervisor

[program:apache]
command=apache2-foreground
autostart=true
autorestart=true
stdout_logfile=/dev/stdout
stdout_logfile_maxbytes=0
stderr_logfile=/dev/stderr
stderr_logfile_maxbytes=0

[program:cron]
command=cron -f
autostart=true
autorestart=true
stdout_logfile=/dev/stdout
stdout_logfile_maxbytes=0
stderr_logfile=/dev/stderr
stderr_logfile_maxbytes=0
EOF

COPY <<'ENTRYPOINT_EOF' /usr/local/bin/docker-entrypoint.sh
#!/bin/bash
set -e

MOODLE_DATABASE_TYPE="${MOODLE_DATABASE_TYPE:-pgsql}"
MOODLE_DATABASE_HOST="${MOODLE_DATABASE_HOST}"
MOODLE_DATABASE_NAME="${MOODLE_DATABASE_NAME:-moodle}"
MOODLE_DATABASE_USER="${MOODLE_DATABASE_USER:-moodle}"
MOODLE_DATABASE_PASSWORD="${MOODLE_DATABASE_PASSWORD:-moodlepass}"
MOODLE_USERNAME="${MOODLE_USERNAME:-admin}"
MOODLE_EMAIL="${MOODLE_EMAIL:-admin@example.com}"
MOODLE_SITE_NAME="${MOODLE_SITE_NAME:-Moodle Site}"

case "${MOODLE_DATABASE_TYPE}" in
    pgsql)       DEFAULT_PORT=5432 ;;
    mysqli)      DEFAULT_PORT=3306 ;;
    mariadb)     DEFAULT_PORT=3306 ;;
    auroramysql) DEFAULT_PORT=3306 ;;
    sqlsrv)      DEFAULT_PORT=1433 ;;
    *)           echo "[init] ERROR: Unsupported MOODLE_DATABASE_TYPE '${MOODLE_DATABASE_TYPE}'. Supported: pgsql, mysqli, mariadb, auroramysql, sqlsrv" >&2; exit 1 ;;
esac

MOODLE_DATABASE_PORT="${MOODLE_DATABASE_PORT:-${DEFAULT_PORT}}"

mkdir -p /var/moodledata
chown www-data:www-data /var/moodledata

echo "[init] Waiting for database (${MOODLE_DATABASE_TYPE}) at ${MOODLE_DATABASE_HOST}:${MOODLE_DATABASE_PORT}..."
until bash -c 'echo > /dev/tcp/${MOODLE_DATABASE_HOST}/${MOODLE_DATABASE_PORT}' 2>/dev/null; do
    sleep 2
done
echo "[init] Database ready."

if [ ! -f /var/www/html/config.php ] && [ -n "${MOODLE_WWWROOT}" ] && [ -n "${MOODLE_PASSWORD}" ]; then
    echo "[init] Running Moodle installer..."
    php /var/www/html/admin/cli/install.php \
        --wwwroot="${MOODLE_WWWROOT}" \
        --dataroot=/var/moodledata \
        --dbtype="${MOODLE_DATABASE_TYPE}" \
        --dbhost="${MOODLE_DATABASE_HOST}" \
        --dbname="${MOODLE_DATABASE_NAME}" \
        --dbuser="${MOODLE_DATABASE_USER}" \
        --dbpass="${MOODLE_DATABASE_PASSWORD}" \
        --dbport="${MOODLE_DATABASE_PORT}" \
        --adminuser="${MOODLE_USERNAME}" \
        --adminpass="${MOODLE_PASSWORD}" \
        --adminemail="${MOODLE_EMAIL}" \
        --fullname="${MOODLE_SITE_NAME}" \
        --shortname="${MOODLE_SITE_NAME}" \
        --non-interactive \
        --agree-license

    chown www-data:www-data /var/www/html/config.php
    chown -R www-data:www-data /var/moodledata
    echo "[init] Moodle installed."
fi

if [ -f /var/www/html/config.php ] && ! grep -q 'sslproxy' /var/www/html/config.php; then
    sed -i '/require_once.*lib\/setup\.php/i $CFG->sslproxy = true;' /var/www/html/config.php
    echo "[init] Added SSL proxy support to config.php."
fi

echo "* * * * * www-data php /var/www/html/admin/cli/cron.php > /dev/null 2>&1" \
    > /etc/cron.d/moodle
chmod 0644 /etc/cron.d/moodle

echo "[init] Starting services..."
exec "$@"
ENTRYPOINT_EOF

RUN sed -i 's/\r$//' /usr/local/bin/docker-entrypoint.sh \
    && chmod +x /usr/local/bin/docker-entrypoint.sh

VOLUME ["/var/moodledata"]

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
    CMD curl -f http://localhost/ || exit 1

ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["/usr/bin/supervisord", "-c", "/etc/supervisor/conf.d/supervisord.conf"]