# 1. База: берем готовый образ Python
FROM python:3.13-slim

# 2. Установка системных инструментов для AI-агента:
# - ripgrep (rg): Молниеносный поиск по коду (обязательно для RAG)
# - jq: Работа с JSON (часто нужно для конфигов)
# - git: Для операций с репозиторием
# - curl - для удобства)
RUN apt-get update && apt-get install -y \
    mc\
    jq \
    git \
    curl \
    unzip \
    locales \
    ripgrep \
    findutils \
    ca-certificates \
    # Если OpenCode требует компиляции чего-либо:
    build-essential \
    && rm -rf /var/lib/apt/lists/*


# Генерация локали (исправление предупреждений) / Исправление локали (чтобы убрать предупреждения en_US.UTF-8)
RUN sed -i -e 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen \
    && dpkg-reconfigure --frontend=noninteractive locales

#
ENV LANG=en_US.UTF-8 \
    LANGUAGE=en_US:en \
    LC_ALL=en_US.UTF-8

# 3. Создаем пользователя (чтобы не работать от root)
# Это важно! Иначе файлы, созданные контейнером, будут принадлежать root.
ARG USERNAME=developer
ARG USER_UID=1000
ARG USER_GID=$USER_UID

RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME

# 4. Переключаемся на этого пользователя
USER $USERNAME

# 5. Устанавливаем рабочую директорию
WORKDIR /home/developer/project

# 6. Создаем папки, которые будут использоваться для монтирования,
# и сразу отдаем их пользователю developer.
# Это предотвратит создание их от имени root.
RUN mkdir -p /home/developer/.local/share/opencode \
    && mkdir -p /home/developer/.config/opencode \
    && chown -R $USER_UID:$USER_GID /home/developer/.local \
    && chown -R $USER_UID:$USER_GID /home/developer/.config

# 7. Установка OPENCODE
# Мы задаем переменную OPENCODE_INSTALL_DIR ПЕРЕД командой curl.
RUN OPENCODE_INSTALL_DIR=/home/developer/.local/bin && \
    curl -fsSL https://opencode.ai/install | bash

# 8. Копируем зависимости
# (используем переменную COPY --chown, чтобы пользователь имел права на файлы)
COPY --chown=$USER_UID:$USER_GID requirements.txt .

# 9. Устанавливаем Python-библиотеки
RUN pip install --no-cache-dir -r requirements.txt
