# 自动更新与协作校对

文本和插件发布 Actions 都在本仓库：文本附件发布到本仓库，独立插件 APK 发布到 [Idoly-localify](https://github.com/DreamGallery/Idoly-localify/releases)。插件源码与采集、翻译工具仓库不运行发布 Actions。独立 [Cloudflare 触发器](../automation/cloudflare-scheduler/README.md) 每天北京时间 00:20（前一日 UTC 16:20）调用发布工作流，也可在 Actions 手动启动。GitHub 自带的 `schedule` 已移除，避免重复触发。首次手动运行默认 `dry_run=true`：会抓取、校验并生成完整包，但不提交译文、不上传或发布。模型调用仍可能发生；同时选择 `no_translate` 可关闭，存在待译内容时会阻止发布。游戏 APK 修补由独立 [Idoly-Patcher](https://github.com/DreamGallery/Idoly-Patcher) 仓库承接。

## 一次性配置

运行器上线后，可手动运行 `Runner environment check` 检查环境，再运行 `Prepare self-hosted release runner` 安装依赖和配置。支持 Ubuntu/Linux x86_64、Python 3.12；依赖保存在运行器用户的 `~/.local/share/idoly-release/`，不需要 sudo。首次下载的工具版本和 Python 依赖摘要会锁定，重跑复用已有安装。

依赖文件有变化时，审阅后在同一准备工作流勾选 `refresh_python_dependencies`，或为脚本添加 `--refresh-python-dependencies`。工具优先保留兼容的已有版本，为新增依赖生成带哈希的锁定记录，并将旧记录保存在运行器的 `.agent-local/dependency-locks/`。现有锁文件校验不符时仍会停止。

引导任务还需要环境 Secret `BOOTSTRAP_PRIVATE_B64`：经维护者明确授权的私密配置包，包含游戏接口参数、专用采集账号及 APK 签名材料。它通过 `scripts/configure_runner.py` 写入权限为 `0600` 的本地文件；重跑保留已刷新的账号令牌，拒绝替换不同签名密钥。运行器保留独立字体包作为结构模板；发布时按插件源码的 `config/font-source.json` 和 `config/love-font-source.json` 下载官方固定版本、生成并校验两份字体。下载与生成结果保存在发布工作目录的 `fonts/` 中。不要把配置包、签名文件或日志提交到仓库。

引导成功后，将任务摘要显示的路径填入 `IDOLY_RUNNER_CONFIG`，先手动运行发布工作流，保持 `dry_run=true` 并选择 `no_translate=true` 做验证；有新待译内容时该验证会停止。验证通过再将 `RELEASE_ENABLED` 设为 `true`。

使用专用、自托管 Linux X64 运行器，不允许外部 PR 使用它。设置 `localization-release` environment，只允许本仓库受保护主分支；启用 CODEOWNERS 审批，限制 `.github/` 修改和默认分支写入权限。没有 `pull_request`、`pull_request_target`、Issue 触发器；外部投稿经审阅合入后只作为 CSV/JSON 数据读取，绝不执行其中的脚本、工作流或命令。Viewer 只能写入其许可的数据路径。

`localization-release` environment secrets：

- `SOURCE_DEPLOY_KEY`：仅用于 `Idoly-localify` 的独立只读 SSH 部署私钥。
- `TOOLKIT_DEPLOY_KEY`：仅用于 `HoshimiToolkit` 的独立只读 SSH 部署私钥。
- `TRANSLATOR_DEPLOY_KEY`：仅用于 `Hoshimi_Teleprompter` 的独立只读 SSH 部署私钥。
- `OPENAI_API_KEY`：增量机器翻译 API 密钥。
- `OPENAI_API_BASE`、`OPENAI_MODEL`：模型 API 地址与模型名称。引导和发布工作流均从此环境的 Secrets 读取；不要放入仓库 Variables 或手动运行参数。
- `PLUGIN_RELEASE_TOKEN`：fine-grained PAT 仅选择 `DreamGallery/Idoly-localify`，授予 **Contents: Read and write**，用于插件 Release、附件、版本标签和 Latest 标记；到期后更新同名 Secret。
- `PATCHER_DISPATCH_TOKEN`：联动修补包时需要。Fine-grained PAT 仅选择目标 Patcher 仓库，授予 **Actions: Read and write**；不需要 Contents 写入权限。

仓库 variables：

- `IDOLY_RUNNER_CONFIG`：运行器本地 JSON 配置的绝对路径。
- `IDOLY_APP_VERSION`：默认 `auto`，每轮从 Google Play 日服页面获取客户端版本，覆盖运行器旧配置；需要固定版本时填写具体版本号。自动获取失败会停止，不沿用过期缓存。
- `RELEASE_ENABLED`：完成预检后设为 `true` 才允许定时或手动正式发布。未开启时，仍可在 `main` 手动运行 `dry_run=true`，不会提交数据或发布。
- 可选 `IDOLY_SOURCE_REF`、`TOOLKIT_REF`、`TRANSLATOR_REF`：默认各代码仓库的 `main`；需要冻结工具版本时设置完整 commit SHA。这些分支仅由可信维护者更新。
- `PATCHER_REPOSITORY`：修补仓库，默认 `DreamGallery/Idoly-Patcher`。
- `TEXT_RELEASES_TO_KEEP`：保留的历史文本版本数，默认 `3`；`0` 关闭清理。手动参数 `text_releases_to_keep` 可覆盖本次设置。

三个部署公钥分别登记在对应代码仓库，关闭写入权限，不复用密钥。所有 checkout 均设置 `persist-credentials: false`。本仓库的数据提交、文本发布和旧版本清理使用内建 `github.token`，job 仅授予 `contents: write`。插件发布时单独使用 `PLUGIN_RELEASE_TOKEN`，结束后恢复本仓库令牌；跨仓库触发 Patcher 使用上述专用 PAT。主分支规则需允许此工作流提交已验证的数据；不允许时会安全失败，不强推。workflow 的分支条件与 environment 部署分支规则都限制 `main`。

发布工作流只接收 `workflow_dispatch`，由 Cloudflare 定时或维护者手动调用。Cloudflare 的专用令牌只需本仓库 Actions 读写权限，保存在 Worker Secret 中。新版插件在源码仓库发布成功后，显式调用 Patcher 的 `workflow_dispatch`，传入确切插件标签；纯文本更新不触发。即使随后文本发布失败，已成功发布的插件仍会触发修补。内建令牌创建的 Release 不能依靠普通事件自动启动另一工作流，见[工作流触发规则](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow)。联动失败可在 Patcher 手动选择该插件版本重试。

API 地址必须是无用户名、密码、查询参数和 fragment 的 HTTPS URL；模型名称必须为单行文本。地址、模型与密钥统一在 `localization-release` 的 Secrets 中设置；手动运行提供 `dry_run`、`no_translate`、`text_releases_to_keep` 和外部触发标识 `schedule_key`（人工操作留空），不接受服务配置参数。环境配置优先于运行器本地 JSON 的兼容配置；工作流不在日志、摘要或发布报告中输出 API 地址和模型名。

本地配置示例（路径是示例，按运行器实际位置填写；此文件不提交）：

```json
{
  "python": "/srv/idoly/venv/bin/python",
  "api_python": "/srv/idoly/api-venv/bin/python",
  "work_dir": "/srv/idoly/cache/release",
  "solis_dir": "/srv/idoly/dependencies/SolisClient",
  "toolkit_config": "/srv/idoly/config/toolkit.ini",
  "octo_settings": "/srv/idoly/config/octo-settings.json",
  "firebase_settings": "/srv/idoly/config/firebase-settings.json",
  "notice_account": "/srv/idoly/config/collector-account.json",
  "font_bundle": "/srv/idoly/config/resource-han-rounded.bundle",
  "signing_env_file": "/srv/idoly/config/signing.json",
  "android_home": "/srv/idoly/android-sdk",
  "java_home": "/usr/lib/jvm/java-17-openjdk-amd64",
  "app_version": "6.0.3",
  "initialize_collector_day": false
}
```

`signing.json` 权限必须为 `0600`，包含 `IDOLY_KEYSTORE_FILE`、`IDOLY_KEYSTORE_PASSWORD`、`IDOLY_KEY_ALIAS`、`IDOLY_KEY_PASSWORD` 四个字符串。它作为 JSON 解析，不使用 shell `source`。保留同一个 keystore 才能让用户覆盖更新 APK。字体 bundle 按[主项目字体构建说明](https://github.com/DreamGallery/Idoly-localify/blob/main/docs/build.md)生成；SolisClient 及其 protobuf/SQLCipher 依赖预先放在配置路径。公告使用已创建的专用 collector，不使用玩家账号、不自动创建账号；需要日初始化时默认停止并报告；已获授权的专用 collector 可在本地配置设置 `initialize_collector_day: true`，仅允许该账号的 Home.Login 日初始化。Octo 与 Firebase 配置留在本地配置目录，工作流不会把它们放入 release。

运行器先安装 Git、GitHub CLI、JDK 17、Android SDK 36、build-tools、NDK 26.3.11579264、CMake 3.22.1。Python 依赖可在三个代码仓库首次 checkout 后安装：

```sh
python3.12 -m venv /srv/idoly/venv
/srv/idoly/venv/bin/python -m pip install \
  -r HoshimiToolkit/requirements.txt \
  -r Idoly-localify/tools/requirements-font.txt \
  -r Idoly-localify/tools/requirements-web.txt
sdkmanager --sdk_root=/srv/idoly/android-sdk \
  "platforms;android-36" "build-tools;36.0.0" \
  "ndk;26.3.11579264" "cmake;3.22.1" "platform-tools"
# API 环境依照 SolisClient 自身 requirements 安装，需能导入 grpc、protobuf、SQLCipher。
chmod 600 /srv/idoly/config/signing.json /srv/idoly/config/collector-account.json
python3 Idoly-localify/tools/release_translations.py \
  --config /srv/idoly/config/runner.json --preflight-only \
  --repository-dir "$PWD/Idoly-localify-translations" \
  --adv-dir "$PWD/Hoshimi-Adv" --toolkit-dir "$PWD/HoshimiToolkit" \
  --translator-dir "$PWD/Hoshimi_Teleprompter"
```

预检不访问游戏接口或发布。正式执行时增加 `--dry-run` 可完整生成并验证产物；第一次需要网络和配置好的模型服务，依赖、账号或译文不完整均停止。不能把“生成了 workflow”当成已配置运行器或已成功运行。

## 发布规则

每轮先检查 Octo、MasterDB 和当前公告，建立最新官方原文；再校验并导入公共 AI CSV。机器翻译与翻译记忆仅处理 AI 层，最后才叠加人工稿并重新检查每行覆盖，避免撤销的人工稿流回机器记忆。只翻译新增或变化后缺失的字段，旧译文与精确原文匹配的缓存优先复用。任何抓取、原文匹配、翻译覆盖或构建失败均不发布。机器稿会按字段和原文安全迁移，变化字段清空后重新翻译；原文发生变化但旧人工稿尚未更新时停止，不自动把旧校对套在新剧情上。

Viewer 正式稿优先级为 `story/reviewed`、`story/human`、`story/ai`。人工稿必须有 `records/<脚本ID>.json` 的完成轨道和匹配 artifact path；CSV 的 `info.text` 必须等于当前 TXT SHA-256，`info.name`、逐行 `id/name/text` 必须与当前原始 CSV 一致。Issue 的开关状态和正文标记仅用于协作展示，不是发布授权；草稿、备份和 `proofread_txt` 不直接进入游戏。PR 必须先合入受保护分支，流水线不会 checkout 投稿分支。

已完成校对的 `story/reviewed` 标题通过 Story 记录对应的剧情资源 ID 关联，只在同条记录原文 `name` 与标题或话数后标题一致时覆盖发布工作区的 MasterDB 译文。同一条记录有多个不同校对标题会阻止发布。`story/human` 正文优先于 AI，但未校对标题不覆盖 MasterDB。完成记录仍有空译文时会阻止发布。人工稿不会回写机器剧情目录；MasterDB 的人工标题覆盖也只用于编译产物。

工作流和脚本从可信的 `main` 读取，协作数据从 `collaboration` 的固定提交读取。草稿保留在协作分支，发布只采用已完成且原文匹配的正式稿；原文迁移保留旧稿和冲突信息，人工确认后才能重新完成。创建任务和同步原文的 Actions 仍选择 `main` 运行，数据写入 `collaboration`；Issue 本身不属于分支。首次初始化可给原文同步工作流设置 `skip_tasks=true`，不创建或修改任务。

完整验证后，机器文本和本批正式稿以一条合并提交进入 `main`，保留截止提交之前的协作历史、作者和时间。合并后的文件仍只包含通过校验的发布内容；草稿和中间编辑会保留在 Git 历史中。无内容变化时不重复提交或发布。

发布记录保存协作截止提交及附件摘要。截止后的协作编辑留到下一批，不重置协作分支。`main` 同时发生变化时停止并重新核对，不强推。文本包绑定确切的数据提交；发布失败优先从运行器的 `frozen-batches/` 恢复该批附件，保留此目录，避免使用后续编辑重建未完成的批次。输出协议为 schema 2：`manifest.json` 引用固定版本 `text-update.zip`，每个文件及整包都有 SHA-256。电话字幕从本批次的 `phone/` 目录打包为 `phone-subtitles.zip`，由同一清单的 `phone_subtitles` 字段提供下载地址和摘要。

视频字幕在 `collaboration` 分支的 `movie/wide/` 和 `movie/tall-in/` 下校对。每条记录的 `startMs`、`endMs` 为起止毫秒，`original` 是原片日文，`text` 是简中译文。发布时，工作流从本批次快照读取时间轴和译文，与实时剧情、主页对话及消息的原文对照一起打包为 `dialogue-subtitles.zip`。清单的 `dialogue_subtitles` 字段提供下载地址和 SHA-256。

版本 Release 先建 draft，上传完整附件后才公开；构建产物还会检查默认关闭自动采集、无临时诊断资源，以及字体摘要与当前配置相符。失败的 draft 可安全重试，已上传同名附件必须摘要相同，差异会停止。APK 仅在源码仓库中 Gradle `versionName` 对应的 `v版本号` Release 尚未发布时构建，采用持久 release 签名。版本标签指向构建所用的源码提交，附件名为 `idoly-localify-版本号.apk`。

插件和文本附件校验成功后，各仓库直接将对应版本标记为 GitHub Latest。文本版本使用 `text-<内容摘要>` 标签；每个版本只保留一份 Release，下载入口为各仓库的 `/releases/latest`。Patcher 从源码仓库读取确切的插件版本及其 SHA-256。

manifest 始终指向对应版本的 `text-<内容摘要>/text-update.zip`，避免更新期间清单与包跨版本混用。切换 Latest 标记不会覆盖附件或移动版本标签；已发布版本的附件只接受摘要相同的重试。

游戏更新地址：

`https://github.com/DreamGallery/Idoly-localify-translations/releases/latest/download/manifest.json`

需要支持 schema 2 ZIP、HTTPS 重定向及 MasterDB 更新的插件版本。文本包只含字典、公告、剧情 TXT 和已验证的 `master-blobs.bin`；源码、构建缓存、账号、日志和签名文件不上传。已发布插件版本缺少对应 APK 时明确停止，不静默跳过。

Latest 标记更新成功后才清理旧文本：默认保留最近 3 个已发布文本版本，并额外保护本轮版本及 GitHub Latest。清理前核对 Latest 的 manifest 指向同一版本；仅删除符合 `text-<16位摘要>` 命名且附件为 manifest、文本 ZIP、可选剧情目录、电话字幕包和剧情字幕包的 Release 及其对应标签，插件、草稿和其他附件不参与清理。删除中断的标签记录在运行器缓存，下次只续清该记录，标签已改变则停止。`dry_run` 不执行清理。

本地人工运行数据出口：

```sh
python3 Idoly-localify/tools/export_translation_sources.py \
  --project Idoly-localify --csv-dir /path/to/current/machine-csv \
  --source-dir /path/to/current/original-txt \
  --repository Idoly-localify-translations
```

默认只列出差异。确认输入是机器译文暂存区后加 `--apply` 写入；可提供 `--collaboration-receipt` 排除人工稿对应的 AI 文件。该命令自身不 commit 或 push。
