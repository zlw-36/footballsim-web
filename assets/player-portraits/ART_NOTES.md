# 球员漫画形象

2026-10-03，使用内置 imagegen 分别生成六张原创透明 PNG，已逐张查看。
用途：创建球员的形象选择、生涯首页球员资料卡；离线本地加载。
源输出保留在 Codex generated_images，本目录保存游戏实际使用的副本。

## 生成提示词摘要

共同要求：一位16–18岁男性新秀，正面头部与上胸像，双肩正立、完整头发，年轻无胡须，原创角色；日本足球漫画笔触、清晰墨线、分层赛璐璐阴影、少量网点，深蓝球衣与青色领口；透明背景，适合96px头像，无文字、队徽、赞助商、首饰、UI或真实球员肖像。

| 文件 | 人物差异提示 |
|---|---|
| career-manga-asia.png | East Asian rookie, short textured black hair, confident friendly expression |
| career-manga-europe.png | European rookie, fair skin, short sandy blond hair swept to side |
| career-manga-africa.png | African rookie, deep brown skin, short textured curls, warm small smile |
| career-manga-south-america.png | South American rookie, warm tan skin, slightly wavy dark brown hair, lively slight smile |
| career-manga-north-america.png | North American rookie, light brown skin, subtle freckles, short auburn curly hair |
| career-manga-oceania.png | Pacific Islander / Oceania rookie, warm brown skin, dark wavy hair combed upward |

洲名用于形象选择标签，不限制国籍、出场资格或能力；所有形象自由选择。


## 2026-10-19 · 21位球员俱乐部形象（本地）

创建球员不再提供原六洲形象，替换为下列21位的漫画形象。形象仅为外观，不绑定国籍、位置、能力或开档球队。已存档的六种旧ID仍可正常显示；旧资源仅用于兼容，不出现在新选择列表中。

| 形象 | 球衣代表俱乐部 |
|---|---|
| 贝克汉姆 | 曼彻斯特联 |
| C罗 | 皇家马德里 |
| 卡卡 | AC米兰 |
| 内马尔 | 巴塞罗那 |
| 姆巴佩 | 巴黎圣日耳曼 |
| 哈兰德 | 曼彻斯特城 |
| 菲利克斯 | 马德里竞技 |
| 贝尔 | 皇家马德里 |
| 武磊 | 西班牙人 |
| 韦世豪 | 广州队 |
| 莫德里奇 | 皇家马德里 |
| 博格巴 | 尤文图斯 |
| 巴洛特利 | 曼彻斯特城 |
| 梅努 | 曼彻斯特联 |
| 赖斯 | 阿森纳 |
| 布冯 | 尤文图斯 |
| 诺伊尔 | 拜仁慕尼黑 |
| 李昊 | 青岛西海岸 |
| 德布劳内 | 曼彻斯特城 |
| 范戴克 | 利物浦 |
| 范志毅 | 上海申花 |

使用内置 image_gen 分别生成人物，再逐张只编辑球衣；采用代表性俱乐部色彩/款式与漫画化队徽，不作为精确逐赛季装备复刻。统一头像构图，保留完整头发，透明背景，门将为门将款。原图与编辑图均保留在 E:/codex/footballsim-2019/artifacts/generated-images/01a0f827-446b-73f3-aa9c-89a61cd0dedc。具体提示词、人物/俱乐部映射及SHA256见 artifacts/player-star-portraits/prompts.json、jersey-prompts.json、original-files.json、asset-manifest.json。

游戏只引用384×384透明WebP（共728624字节）；俱乐部版原PNG共37544348字节仅存artifacts，不打入public。使用Chrome Canvas做格式/尺寸优化，未重绘脸部或裁掉发型。缩略图延后加载与异步解码，选择预览复用同一资源。未来运行 optimize-artwork.py 会保留这些独立生成的映射。

## 2026-10-20 五人辨识度修订（本地）

贝林厄姆、亚马尔、梅努、韦世豪、李昊以本人照片为面部依据重做，保留真实比例，通过线稿/阴影表现漫画风，禁止继续用通用头像替代面部特征。本轮球衣无队徽、品牌及赞助文字；韦世豪为成都色彩，李昊为深色门将款。旧节中的广州球衣和漫画徽记仅描述旧版，已被本轮五人的无标志版本替代。五张384透明WebP共175396字节，原画/提示词/照片来源/桌面诊断保存在artifacts/real-player-start，完整原画在artifacts/generated-images/01a0f827-446b-73f3-aa9c-89a61cd0dedc。最终形象由用户审阅，不以自动解码通过代替辨识度认可。

### 2026-10-20 德布劳内发型

德布劳内改为参考2026-05-22那不勒斯拍摄照的向后梳长顶部与整齐两侧，保留原漫画脸和无标志天蓝球衣。显示资源career-manga-de-bruyne-hair-v4.webp，384透明，35778字节；完整原画、提示词与来源见artifacts/real-player-start/de-bruyne-hair.json。旧图保留，本地未发布。

### 2026-10-20 用户最终明确的头像构图参考

五人修订以现有德布劳内hair-v4头像为漫画画法与构图样例：完整头部和双肩，少量上胸，球衣延伸下沿，不是极近头颈切片或半身动作。本人特征不能借用样例脸部。贝林微抬下巴庆祝神态，亚马尔保留笑容与金色发梢，梅努/韦世豪/李昊分别保留自己的面部特征。最终显示资源manga-shoulder-v5，五张178608字节。提示词、保留的中间稿、来源与检查见artifacts/real-player-start/manga-shoulder-v5*.json，HANDOFF221。以该标准替代前述过度写实五人稿和过紧裁剪；旧原图不删除。本地未发布，仍待用户审阅风格与辨识度。

## 1.12.0 最终头像规则（2026-10-20）

本节覆盖前面各阶段的选图说明。最终创建页28款头像、25名真实球员；梅西、穆西亚拉、维尔茨按用户最新要求不提供创建头像与开档入口。贝尔、博格巴、巴洛特利为自创额外形象。此前取消人物的中间稿保留在artifacts中作来源记录。

以卡卡、菲利克斯、C罗、贝尔四张为漫画画法标准，通过HTML参考板统一眼睛与五官线条、分块头发、脸颈阴影与排线，同时保留各人的真实特征。参考板与最终全组预览在artifacts/previews/game-review/portrait-style-reference.html/png和portrait-collection-1000-light.png。生成使用内置image_gen；HTML/Canvas负责参考排版与显示资源导出，不用CSS滤镜假装重绘人物。

李昊使用用户提供的紫色门将照片，补脸部阴影、收窄肩部；武磊使用2024年夺冠后的自然露齿笑参照；韦世豪以国家队正面照与成都报道图核对后纠正脸型眉眼；贝林厄姆正面平视，覆盖此前抬头庆祝版本。德布劳内保留向后梳的新发型。球衣无队徽、品牌标志及赞助文字，完整原图和未选版本保留。

最终28张显示资源为384×384透明WebP，共1034538字节，经artwork-variants映射，稳定头像ID不变；非方形原画按比例取方形显示区域，不拉伸五官。原画与显示图SHA256见artifacts/real-player-start/asset-manifest-final.json，最终选图/提示词在各人selected.json、board-style-final.json与li-hao-shoulders-final.json。旧预览路径保留作历史，不再将旧版本当作当前游戏资源。


## Confirmed Raul and Messi portraits (2026-10-26)

- User approved the displayed Raul v3 manga and Messi round-collar/wide-stripe edit with “做完后更新”. Canonical Raul/Messi IDs now use their confirmed384px transparent WebP derivatives. Preserve the earlier Messi source in artifacts/raul-real-start/messi-before.*. Never reuse rejected Raul SVG/v2 photo-like drafts.
- Raul real-start identity is scenario-raul / specialPlayerKey raul:26,Spain,Real Madrid,CF,left foot,overall/potential92. This is a fictional gameplay rating; keep stable identity and no custom-avatar access. Do not recreate a taken-over player on migration.
- Catalogue7/fixedNpc4/currentPeak to catalogue8 is an add-only Raul migration. Preserve existing player payload/order and unrelated club metadata; older/incomplete flags retain full repair. Re-evaluate this explicit version guard when future catalogue content changes; do not widen it into a blanket migration skip. Evidence: artifacts/raul-messi-integration/REPORT.md.


## 1.19.6/code78发布（2026-10-26）

HANDOFF293的劳尔真实开档、已确认头像、梅西换衣/透明边缘及只补劳尔的迁移已发布，包含1.19.5及此前内容。https://github.com/zlw-36/football-android-updates/releases/tag/v1.19.6。用户在预览后“做完后更新”已确认本轮；拒绝的SVG/照片感稿不接入。134规则、54最终完整App创建/保存/重进检查、原签名/APK摘要/签名增量/公开HTTPS核对通过。两次构建的图片内容哈希稳定，只有梅西和新增劳尔两张显示图有变更。原生/保存兼容；未真机安装、实际Android更新或完整多年验证；网页停用。旧“待确认/本地未发布”为历史阶段，见HANDOFF294与artifacts/release-1.19.6/REPORT.md。
