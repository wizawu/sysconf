FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive
ENV PATH=/opt/jdk/bin:/opt/gradle/bin:$PATH
RUN sed -i 's|http://.*.ubuntu.com/ubuntu|http://mirrors.tuna.tsinghua.edu.cn/ubuntu|g' /etc/apt/sources.list.d/ubuntu.sources
RUN apt-get update -qq && \
    apt-get install -y --no-install-recommends \
        python3 \
        python3-pip \
        ca-certificates \
        curl \
        ffmpeg \
        git \
        git-lfs \
        jq \
        npm \
        xclip \
        xsel \
        wget \
        && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

RUN test -f /usr/bin/python || ln -sf /usr/bin/python3 /usr/bin/python
ENV PIP_BREAK_SYSTEM_PACKAGES=1
ENV PIP_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple
RUN pip install --no-cache-dir playwright==1.61.0 \
    beautifulsoup4 easyofd ffmpeg-python lxml markdown markdownify openpyxl pandas pdfplumber pillow pyotp pypdfium2 python-docx pyyaml requests

ENV PLAYWRIGHT_BROWSERS_PATH=/var/lib/playwright
RUN playwright install --with-deps chromium
ENV CHROME_EXECUTABLE_PATH=/var/lib/playwright/chromium-1228/chrome-linux64/chrome

# https://github.com/earendil-works/pi/releases
RUN wget -q -O- https://github.com/earendil-works/pi/releases/download/v1.11.0/pi-linux-x64.tar.gz | \
    tar zxf - -C /usr/local && \
    ln -sf /usr/local/pi/pi /usr/bin/pi && \
    pi install npm:pi-mcp-adapter && \
    pi install npm:pi-a2a-adaptor && \
    pi install npm:@the-agency/pi-spec-kit

# https://github.com/openai/codex/releases
RUN npm install -g @openai/codex@0.180.0 && \
    npm cache clean --force

# https://github.com/MiniMax-AI/minimax-code/releases
RUN npm install -g @minimax-ai/code@0.9.2 && \
    npm cache clean --force

# https://github.com/MoonshotAI/kimi-code/releases
RUN wget -q -O /usr/bin/kimi https://code.kimi.com/kimi-code/binaries/2.11.0/kimi-code-linux-x64 && \
    chmod +x /usr/bin/kimi

RUN chmod 755 /usr/bin && chmod -R a+rX /root

RUN mkdir -p /home/wizawu/.agents && \
    chmod a+w /home/wizawu && \
    git clone --depth 1 https://github.com/anthropics/skills.git /tmp/skills && \
    rm -rf /tmp/skills/skills/claude-api && \
    mv /tmp/skills/skills /home/wizawu/.agents/skills && \
    rm -rf /tmp/skills

COPY browser/SKILL.md browser/browse.py /home/wizawu/.agents/skills/browser/
COPY effective-coding/SKILL.md /home/wizawu/.agents/skills/effective-coding/

RUN mkdir -p /home/wizawu/.agents/skills/grilling && \
    wget -q -O /home/wizawu/.agents/skills/grilling/SKILL.md \
    https://raw.githubusercontent.com/mattpocock/skills/main/skills/productivity/grilling/SKILL.md && \
    cd /home/wizawu/.agents/skills/grilling && \
    echo '' >> SKILL.md && \
    echo 'If a single round has more than 3 questions, ask them one by one instead of listing them all at once.' >> SKILL.md

RUN mkdir -p /home/wizawu/.agents/skills/grill-with-docs && \
    wget -q -O /home/wizawu/.agents/skills/grill-with-docs/SKILL.md \
    https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/domain-modeling/SKILL.md && \
    cd /home/wizawu/.agents/skills/grill-with-docs && \
    printf '\n\n' >> SKILL.md && \
    wget -q -O - https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/domain-modeling/GLOSSARY-FORMAT.md >> SKILL.md && \
    printf '\n\n' >> SKILL.md && \
    wget -q -O - https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/domain-modeling/ADR-FORMAT.md >> SKILL.md && \
    sed -i 's|^name:.*|name: grill-with-docs|' SKILL.md && \
    sed -i "s|^description:.*|description: A relentless interview combining [grilling](../grilling/SKILL.md) and domain-modeling to sharpen plans and domain terminology, and write GLOSSARY.md and ADRs.|" SKILL.md && \
    sed -i -e 's|(\./GLOSSARY-FORMAT\.md)|(#glossarymd-format)|g' -e 's|(\./ADR-FORMAT\.md)|(#adr-format)|g' SKILL.md

RUN mkdir -p /home/wizawu/.agents/skills/git-commit && \
    wget -q -O /home/wizawu/.agents/skills/git-commit/SKILL.md \
    https://raw.githubusercontent.com/github/awesome-copilot/refs/heads/main/skills/git-commit/SKILL.md && \
    cd /home/wizawu/.agents/skills/git-commit && printf '\n## Commit Message Language\n\n' >> SKILL.md && \
    echo 'If the git remote is github.com, write the commit message in English using English punctuation.' >> SKILL.md && \
    echo 'For git remotes on other domains, write the commit message in Chinese using English punctuation.' >> SKILL.md
