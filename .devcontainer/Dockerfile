
FROM ubuntu:24.04

ARG WWWGROUP=1000
ARG NODE_VERSION=20

WORKDIR /var/www/html

ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=UTC

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Install system dependencies and PHP 8.3
RUN apt-get update -o APT::Update::Error-Mode=any \
    && apt-get install -y --no-install-recommends \
       ca-certificates curl gnupg gosu zip unzip git libcap2-bin \
       libpng-dev python3 dnsutils librsvg2-bin fswatch postgresql-client tzdata \
       php8.3-cli php8.3-dev php8.3-sqlite3 php8.3-pgsql \
       php8.3-gd php8.3-curl php8.3-imap php8.3-mbstring \
       php8.3-xml php8.3-zip php8.3-bcmath php8.3-intl \
       php8.3-readline php8.3-pcov php8.3-xdebug php8.3-opcache \
    && ln -snf /usr/share/zoneinfo/$TZ /etc/localtime \
    && echo "$TZ" > /etc/timezone \
    && curl -fsSL https://deb.nodesource.com/setup_${NODE_VERSION}.x -o /tmp/node-setup.sh \
    && bash /tmp/node-setup.sh \
    && apt-get install -y --no-install-recommends nodejs \
    && npm install -g npm@10 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/node-setup.sh

# Install Composer from its official image
COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

# PHP configuration
RUN setcap 'cap_net_bind_service=+ep' /usr/bin/php8.3 \
    && echo 'opcache.enable_cli=1' > /etc/php/8.3/cli/conf.d/99-opcache-cli.ini

# Create development user without GID conflicts
RUN if ! getent group "$WWWGROUP" >/dev/null; then groupadd -g "$WWWGROUP" sail; fi \
    && useradd -ms /bin/bash --no-user-group -g "$WWWGROUP" -u 1337 sail \
    && chown sail:"$WWWGROUP" /var/www/html

EXPOSE 80 5173

# Keep the development container running
CMD ["sleep", "infinity"]
