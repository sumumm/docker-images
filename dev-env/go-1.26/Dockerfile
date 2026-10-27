FROM debian:bookworm

LABEL maintainer=sumu

ARG GO_VERSION=go1.26.1
ARG UPX_VERSION=5.1.1

# 系统消息为英文，但仍支持 UTF-8 字符编码、设置时区、避免交互式提示等
ENV TZ=Asia/Shanghai
ENV LC_ALL=C.UTF-8
ENV LANGUAGE=C.UTF-8
ENV LANG=C.UTF-8
ENV DEBIAN_FRONTEND=noninteractive

ENV GOPATH=/root/go
ENV PATH="${PATH}:${GOPATH}/bin"
ENV GOPROXY="https://goproxy.cn,direct"


# 修改软件源并更新软件包
RUN apt-get update && \
    apt-get install -y curl wget unzip git openssh-server vim zsh &&\
    apt-get install -y bsdextrautils bison build-essential &&\
    apt-get clean && rm -rf /var/lib/apt/lists/* /var/cache/apt/*

# upx(压缩go可执行文件的工具)
RUN wget https://github.com/upx/upx/releases/download/v${UPX_VERSION}/upx-${UPX_VERSION}-amd64_linux.tar.xz &&\
    tar xf upx-${UPX_VERSION}-amd64_linux.tar.xz &&\
    chmod +x upx-${UPX_VERSION}-amd64_linux/upx &&\
    mv upx-${UPX_VERSION}-amd64_linux/upx /usr/bin/upx &&\
    rm -rf upx-${UPX_VERSION}-amd64_linux && rm -f upx-${UPX_VERSION}-amd64_linux.tar.xz

# gvm 安装脚本是 bash 脚本，所以这里需要使用 bash
RUN ["/bin/bash", "-c", "bash < <(curl -s -S -L https://raw.githubusercontent.com/moovweb/gvm/master/binscripts/gvm-installer) &&\
    source ~/.bashrc && gvm install ${GO_VERSION} -B && gvm use ${GO_VERSION} --default &&\
    go install -v golang.org/x/tools/gopls@latest"]

# install vscode and extension
RUN curl -fsSL https://code-server.dev/install.sh | sh &&\
    code-server --install-extension cnbcool.cnb-welcome &&\
    code-server --install-extension redhat.vscode-yaml &&\
    code-server --install-extension cloudstudio.live-server &&\
    code-server --install-extension tencent-cloud.coding-copilot &&\
    code-server --install-extension PKief.material-icon-theme &&\
    code-server --install-extension github.github-vscode-theme &&\
    code-server --install-extension EditorConfig.EditorConfig &&\
    code-server --install-extension golang.go

# zsh终端安装与配置(code-server 默认使用 zsh 终端)
COPY ../../common/scripts ./scripts
RUN sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" && \
    git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions && \
    git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting && \
    chmod +x ./scripts/*.sh && \
    ./scripts/add-zsh-plugins.sh zsh-autosuggestions zsh-syntax-highlighting && \
    ./scripts/set-zsh-env.sh && \
    echo 'setopt NO_AUTO_REMOVE_SLASH' >> /root/.zshrc && \
    echo '[[ -s "$HOME/.gvm/scripts/gvm" ]] && source "$HOME/.gvm/scripts/gvm"' >> /root/.zshrc && \
    mkdir -p ~/.oh-my-zsh/completions && \
    chsh -s $(which zsh)

# 在最开始 source /etc/profile 
RUN sed -i '1isetopt NULL_GLOB 2>/dev/null\n\
source /etc/profile\n\
unsetopt NULL_GLOB 2>/dev/null\n\
' $HOME/.zshrc

COPY ../../common/settings.json /root/.vscode-server/data/Machine/settings.json
COPY ../../common/settings.json /root/.local/share/code-server/Machine/settings.json
COPY ../../common/gitconfig /root/.gitconfig

ENV PATH=/root/.gvm/pkgsets/${GO_VERSION}/global/bin:/root/.gvm/gos/${GO_VERSION}/bin:/root/.gvm/pkgsets/${GO_VERSION}/global/overlay/bin:$PATH

# 无头浏览器 + agent 技能：供各 agent 做前端自动化测试、调用通用技能
# 与 node-24.x/Dockerfile 的对应段落保持一致，唯一差异是起点：
#   node 镜像天然带 node/npm，go 镜像没有，所以先复用同一份脚本装 node
#   （node 仅作为 playwright / skills CLI 的宿主，不影响 gvm 管理的 go 环境）
# 浏览器本体（playwright + chromium + CJK 字体/xvfb）由 my-linux/Frontend/playwright.sh 安装：
#   apt 包清单、烟测逻辑都收在脚本里，node/python 等镜像复用同一脚本
#   脚本默认装 latest（不锁 playwright 版本），需要复现某次构建时再显式传 PLAYWRIGHT_VERSION=x.y.z
# 为什么这条 ENV 必须留在 Dockerfile 而不能只靠脚本 export：
#   脚本内的 export 只对当次 RUN 生效，不会写进镜像；
#   而默认的 ~/.cache/ms-playwright 会随运行用户变化，固定目录下非 root 跑 agent 也能复用
# 注意: 不锁版本 + Docker 层缓存 = 这个 RUN 会被缓存跳过，latest 不会真的重新解析，
#   即"每次构建都拉最新"并不成立；要真正做到，构建时必须禁用缓存
#   （./build.sh -f，即 docker build --no-cache），代价是整个镜像从 apt 开始全量重跑
# 实测踩坑记录（都体现在脚本里）：缺 CJK 字体时中文页面截图全是豆腐块但用例照样 pass；
#   playwright uninstall --all 不会删除 chromium headless shell
ENV PLAYWRIGHT_BROWSERS_PATH=/opt/ms-playwright

# 安装 node 和无头浏览器
RUN git clone https://cnb.cool/sumu.k/my-linux /tmp/my-linux &&\
    cd /tmp/my-linux/Frontend &&\
    chmod +x *.sh &&\
    bash -c 'NODE_VERSION=24 ./nodejs.sh' &&\
    bash -c './playwright.sh' &&\
    rm -rf /tmp/my-linux

# 安装 CNB 官方技能（cnb-skill 仓库 14 个 cnb-* 技能）
# 前置依赖：cnb-cli 提供 `cnb` 命令（技能内部会调用它），skills CLI 提供 `npx skills`
# 必须放在 node 安装之后：npm/npx 均来自上面的 nodejs.sh
# nodejs.sh 已把 npm 全局前缀设为 ~/.npm-global，但它只写入 ~/.bashrc/~/.zshrc，
# 非交互的 RUN 环境取不到，故这里显式补进 PATH
ENV PATH="/root/.npm-global/bin:${PATH}"
# 默认「全局规范目录 + 软链接」模式，实测落盘：
#   ~/.agents/skills/<skill>      真实文件（OpenCode 等 universal agent 直接读取）
#   ~/.claude/skills/<skill>      软链接 -> ../../.agents/skills/<skill>
#   ~/.codebuddy/skills/<skill>   软链接 -> ../../.agents/skills/<skill>
# 显式指定 --agent 而非依赖自动探测，避免构建期 agent 目录尚未生成导致漏链
RUN npm install -g @cnbcool/cnb-cli skills@1.5.23 && \
    npx skills add https://cnb.cool/cnb/skills/cnb-skill.git -g -y --agent codebuddy --agent claude-code --agent opencode && \
    cnb --version && \
    ls /root/.agents/skills

# 安装 skills（软链接安装，推荐）, 当 存在一个 ~/.codebuddy/skills/SKILL.md 的时候会导致codebuddy 无法正常读取用户 siklls
# 软链接方式通过 ~/.smskills 中间镜像层解耦仓库路径，删除临时克隆目录后 agent 链接不会断
# 先 update 做本地镜像，再用 link 按需链接指定工具
# 安装完 skills 后接着安装 rules（全局规则，源为同仓库 rules/AGENTS.md：文件编码、画图技能选择等工程规则）
# rules 为复制模式（非软链、无镜像层）：目标都是「文件」，软链易在工具重写源文件时断链，仓库规则变更后重跑 install 即可
# rules 安装到与 ubuntu-22.04 基础镜像相同的 5 个工具，实测落盘：
#   claude    ~/.claude/CLAUDE.md
#   opencode  ~/.config/opencode/AGENTS.md
#   codebuddy ~/.codebuddy/rules/agents-rules/RULE.mdc（用户规则；CODEBUDDY.md 只在项目根目录生效，故不写该文件）
#   zcode     ~/.zcode/AGENTS.md
#   dsh       ~/.dsh/AGENTS.md
# 注：本镜像未安装 zcode / dsh CLI，规则文件先落盘占位，运行时自行装工具即生效（与基础镜像为二者装 skills 的做法一致）
# 逐个显式指定工具而非 install 全部，与上面的 skills 口径一致；rules 带 force：
# 构建期无 TTY，目标已存在且与仓库源不一致时会交互询问是否覆盖，force 跳过询问直接覆盖
RUN git clone https://cnb.cool/smk.h/my-skills /tmp/my-skills &&\
    chmod +x /tmp/my-skills/linux-skills.sh /tmp/my-skills/linux-rules.sh &&\
    /tmp/my-skills/linux-skills.sh update &&\
    /tmp/my-skills/linux-skills.sh link claude &&\
    /tmp/my-skills/linux-skills.sh link opencode &&\
    /tmp/my-skills/linux-skills.sh link codebuddy &&\
    /tmp/my-skills/linux-rules.sh install claude force &&\
    /tmp/my-skills/linux-rules.sh install opencode force &&\
    /tmp/my-skills/linux-rules.sh install codebuddy force &&\
    /tmp/my-skills/linux-rules.sh install zcode force &&\
    /tmp/my-skills/linux-rules.sh install dsh force &&\
    ls /root/.claude/CLAUDE.md /root/.config/opencode/AGENTS.md /root/.codebuddy/rules/agents-rules/RULE.mdc /root/.zcode/AGENTS.md /root/.dsh/AGENTS.md &&\
    rm -rf /tmp/my-skills
