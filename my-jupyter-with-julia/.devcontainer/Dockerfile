FROM okatsn/my-jupyter-with-julia:v2026e

USER root

RUN apt-get update && \
    apt-get -y install \
    fontconfig \
    # # DejaVu Sans & DejaVu Sans Mono (required by Documenter's documenter.sty)
    fonts-dejavu \
    # # Install Tinos (the best Times New Roman alternative)
    # fonts-croscore \
    # # 中文類楷體
    # fonts-arphic-ukai \
    # # Google Notos
    # fonts-noto-cjk \
    # fonts-noto-cjk-extra \
    # fonts-noto-color-emoji \
    # fonts-font-awesome \
    # # Copilot sandboxing
    bubblewrap \
    socat \
    # For coiplot sandboxing to work. Also read [MyVSCodeSettings/init_ubuntu/README.md](https://github.com/okatsn/MyVSCodeSettings/blob/main/init_ubuntu/README.md):
    slirp4netns \
    iptables \
    uidmap \
    # # [DOCX] Install imagemagick that allows png-jpg conversion
    # # - Rotate image in-place: `mogrify -rotate 90 sancen-1-photo-4.png`
    # imagemagick \
    # # PDF utilities
    ghostscript \
    # # git-crypt
    # git-crypt \
    # gnupg \
    # # [DOCX] For Claude `docx` skill (okatsn/claude-skills)
    # NOTE: `libreoffice` may conflict to VSCode "LanguageTool Client" (Error -32603). In such case, install `libreoffice-writer-nogui` instead.
    # # libreoffice \
    # libreoffice-writer-nogui \
    # # [DOCX] Required to repack edited documents
    # zip \
    # # [DOCX] soffice.py compiles a socket shim if AF_UNIX sockets are blocked (e.g., in a sandbox)
    # gcc \
    # libc6-dev \
    # # [DOCX] Same metrics as Calibri and Cambria, for truer previews
    # fonts-crosextra-carlito \
    # fonts-crosextra-caladea \
    # # For PDF ingestion
    poppler-utils \
    ## When npm is required:
    # 1. For `npx degit`; it costs around 366 MB.
    # 2. [DOCX] npm is required for `npm install -g docx` (docx skill: creating new Word documents)
    # NOTE: Install nodejs with nodesource setup script in the previous [OJS] block automatically has npm installed. Enable both may result in conflicts.
    # npm \
    # # Final clean
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    && fc-cache -f -v

# # [DOCX] For pdf to docx converting skills; `lxml` and `defusedxml` are imported by the docx skill scripts
# RUN pip install pdf2docx lxml defusedxml


# # # [OJS] For Observable Framework (with `curl` and `ca-certificates` already available)
# RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
#     && apt-get install -y \
#     gnupg \
#     nodejs \
#     ## Final clean
#     && apt-get clean \
#     && rm -rf /var/lib/apt/lists/*

# # [OJS] Verify Node.js and NPM installation
# RUN node -v && npm -v

# # [OJS] Install Observable CLI globally
# RUN npm install -g @observablehq/framework


# # Make globally installed npm packages resolvable via require()
# ENV NODE_PATH=/usr/lib/node_modules
# # For docx skill
# RUN npm install -g docx@9.23.0


# ## Install fonts that supports smcp
# RUN wget https://github.com/adobe-fonts/source-serif/archive/refs/heads/release.zip -O /tmp/temp123.zip  \
#     && unzip /tmp/temp123.zip -d /tmp/temp123  \
#     && mkdir -p /usr/share/fonts/opentype/source-serif-pro \
#     && cp /tmp/temp123/source-serif-release/OTF/*.otf /usr/share/fonts/opentype/source-serif-pro/ \
#     && fc-cache -fv \
#     && rm -rv /tmp/temp123 \
#     && rm -rv /tmp/temp123.zip


# # [DOCX] Map Traditional Chinese Word fonts to installed equivalents
# COPY <<EOF /etc/fonts/conf.d/65-zhtw-word.conf
# <?xml version="1.0"?>
# <!DOCTYPE fontconfig SYSTEM "fonts.dtd">
# <fontconfig>
#   <alias binding="same"><family>DFKai-SB</family><prefer><family>AR PL UKai TW</family></prefer></alias>
#   <alias binding="same"><family>標楷體</family><prefer><family>AR PL UKai TW</family></prefer></alias>
#   <alias binding="same"><family>PMingLiU</family><prefer><family>Noto Serif CJK TC</family></prefer></alias>
#   <alias binding="same"><family>新細明體</family><prefer><family>Noto Serif CJK TC</family></prefer></alias>
#   <alias binding="same"><family>MingLiU</family><prefer><family>Noto Serif CJK TC</family></prefer></alias>
#   <alias binding="same"><family>細明體</family><prefer><family>Noto Serif CJK TC</family></prefer></alias>
#   <alias binding="same"><family>Microsoft JhengHei</family><prefer><family>Noto Sans CJK TC</family></prefer></alias>
#   <alias binding="same"><family>微軟正黑體</family><prefer><family>Noto Sans CJK TC</family></prefer></alias>
# </fontconfig>
# EOF


# ## Install tectonic LaTeX engine (prebuilt static binary, v0.15.0)
# # See https://github.com/tectonic-typesetting/tectonic/releases for latest version.
# # Install tectonic if you need to compile docs to PDF using Documenter.jl (requires LaTeX utilities).
# ARG TECTONIC_VERSION=0.15.0
# RUN wget -q \
#     "https://github.com/tectonic-typesetting/tectonic/releases/download/tectonic%40${TECTONIC_VERSION}/tectonic-${TECTONIC_VERSION}-x86_64-unknown-linux-musl.tar.gz" \
#     -O /tmp/tectonic.tar.gz \
#     && tar -xzf /tmp/tectonic.tar.gz -C /usr/local/bin \
#     && chmod +x /usr/local/bin/tectonic \
#     && rm /tmp/tectonic.tar.gz

# # Install JQ
# RUN sudo apt update && sudo apt install -y jq

# Prepare ~/.copilot for the non-root user. The named volume mounted there copies this ownership on first creation (an existing volume keeps its old ownership), and the bind-mount targets are created inside it.
# NOTE: `jovyan` is the user in the base image.
RUN install -d -m 0700 -o jovyan -g "$(id -gn jovyan)" /home/jovyan/.copilot \
    && install -d -m 0755 -o jovyan -g "$(id -gn jovyan)" \
    /home/jovyan/.copilot/agents \
    /home/jovyan/.copilot/instructions

USER $NB_USER

# Force Julia's Pkg to use the git CLI instead of LibGit2.
# This streamlines the process of adding package which is private but registered on public registry.
ENV JULIA_PKG_USE_CLI_GIT=true