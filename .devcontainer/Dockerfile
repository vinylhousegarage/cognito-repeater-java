FROM maven:3-amazoncorretto-25

RUN dnf install -y \
        git \
        gzip \
        jq \
        less \
        shadow-utils \
        tar \
        tree \
        unzip \
        zip \
        zsh \
    && dnf clean all

ARG USERNAME=user
ARG USER_UID=1000
ARG USER_GID=1000

RUN groupadd --gid ${USER_GID} ${USERNAME} \
    && useradd --uid ${USER_UID} \
        --gid ${USER_GID} \
        --create-home \
        --shell /bin/zsh \
        ${USERNAME}

ENV MAVEN_CONFIG=/home/${USERNAME}/.m2

USER ${USERNAME}

RUN git clone --depth 1 \
    https://github.com/zsh-users/zsh-autosuggestions.git \
    /home/${USERNAME}/.zsh/zsh-autosuggestions

RUN git clone --depth 1 \
    https://github.com/zsh-users/zsh-syntax-highlighting.git \
    /home/${USERNAME}/.zsh/zsh-syntax-highlighting

COPY --chown=${USERNAME}:${USERNAME} .zshrc /home/${USERNAME}/.zshrc
