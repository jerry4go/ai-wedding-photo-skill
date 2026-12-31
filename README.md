# AI 婚纱照生成 Skill（适配版）

传上新人正脸照，选 9 种风格之一，导演式分镜逐张生成 6-9 张成套婚纱照：日系胶片、韩系极简、海边度假、法式复古花园、赛里木湖莫奈、从校服到婚姻、公路旅行、宠物家庭、暖金电影花园。保脸型发型眼镜，不自动瘦脸美白，猫狗可入镜。

## 来源与适配

源自 [wenyachen/ai-wedding-photo-skill](https://github.com/wenyachen/ai-wedding-photo-skill)（MIT）。本仓为 Muse 本地适配版：直接生图逐张生成、先出 1 张代表帧确认再补整套、可与电子请柬打包交付。原仓风格样片图肖像权未随仓库授权，本仓不收录样片图。

## 内容

- `SKILL.md`：工作流、保脸规则、分镜多样性硬规矩、本地适配
- `references/styles.md`：9 种风格定义
- `references/shot-direction.md`：导演式分镜规则
- `references/model-adapters.md`：各生图模型提示词适配
- `scripts/make_contact_sheet.py`：9 张拼九宫格预览

## 使用

把本目录放进 agent 的 skills 目录，发新人正脸清晰照并选风格即可。侧脸像不像本人是已知短板，侧面镜头尽量提供侧脸参考照。
