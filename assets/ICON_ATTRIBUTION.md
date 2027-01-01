# Icon asset sources

- Country flags are copied from `lipis/flag-icons` and distributed under its MIT license.
- Club crests are copied from `JoseArroyave/football-logos`; individual crests are trademarks of their respective clubs and are shown only to identify teams.
- The bundled flag license is available in [`country-flags/LICENSE`](country-flags/LICENSE).
- The bundled crest repository license is available in [`club-badges/LICENSE`](club-badges/LICENSE); individual club marks retain their respective ownership.
- All files are stored locally so match screens do not depend on remote image servers.
- Club crest coverage: 506/506 current loaded clubs (489 SVG, 17 PNG), plus one retained historical Monarcas Morelia crest. All 104 second-division clubs and the 17 previous gaps are mapped. Initials remain only an image-error fallback.
- Supplemental PNG crests come from TheSportsDB, with individual team-page IDs, aliases and asset URLs recorded in `data/2019-20/club-badge-supplements.json` and the badge index. Club marks remain owned by their clubs; repository/API access is not a grant of trademark rights.
- Sources are not limited to FIFA20. Some badges use a later crest edition or rebranded name for the same club (e.g. Guangzhou City / Guangzhou R&F, Hebei FC / Hebei China Fortune). This is an identity mapping, not a claim that all editions are exactly from 2019. Guangzhou R&F is distinct from Guangzhou Evergrande; Shenzhen FC is distinct from Shenzhen Xinpengcheng; San José of Oruro is distinct from Gualberto Villarroel San José.
- `node scripts/fill-missing-club-badges.mjs` downloads only unsourced entries from the reviewed supplemental manifest; the original icon downloader preserves already sourced entries and scene attribution.
- Country flag coverage: 271 bundled flags; nationality aliases cover the playable roster and registered tournament countries. Other territory and confederation flags remain available in the shared component but are not treated as playable national teams.

## Scene usage

| Artwork | Game use |
| --- | --- |
| `career-manga-hero.png` | Lobby, career choices and transfer offers |
| `career-manga-creation.png` | Player creation and recovery |
| `career-manga-matchday.png` | Matchweek, national-team and club-cup fixtures |
| `career-manga-goal.png` | Recorded goals and assists |
| `career-manga-retirement.png` | Retirement farewell |
| `career-manga-premier-champion-v2.png` | User supplied reference, used for the English league championship |
| `career-manga-golden-boy-v2.png` | User supplied reference, used for Golden Boy |
| `career-manga-bundesliga-champion-v2.png` | Generated team scene holding the German championship plate |
| `career-manga-*-ceremony-v2.png` | Corresponding painted cup/award held by the player; scene selection in `data/award-scenes.json` |
| `career-manga-fifa-best-ceremony-v3.png` | Final FIFA The Best scene with historic leather-panel ball seams; its v2 is retained as an unused iteration |
| `career-manga-award-stage.png` / `career-manga-champion-stage.png` | Previous neutral stages retained as legacy fallback for unrecognized honours |

The original `career-manga-award.png` and `career-manga-champion.png` are retained as art references. Their painted generic trophies are not used to represent a specific earned award.

The v2 paintings follow the two user supplied references, generated with the built-in image tool and bundled locally. Exact prompts are in `scripts/award-art-prompts.json`, common direction in `scripts/award-art-direction.md`. They are artistic interpretations, not photographs or dimensionally verified replicas. Titles, clubs and nationalities remain real UI text/badges. Regional competitions and individual categories without a universal official award are game interpretations. No images are fetched from an external service during gameplay.


## 本地资源优化说明（2026-10-11）

游戏继续使用已有足球漫画插画。78张插画与人物形象生成了适合手机展示的WebP副本，PNG原稿完整保留在项目public/assets，实际游戏优先使用副本；没有重绘、替换队徽国旗或降低奖杯模型分辨率。此前PNG文件名记录保留素材来源意义。历史莫纳尔卡斯莫雷利亚徽章继续用于旧球队名称，不作为新增活动球队。

图片格式与文件大小调整不改变素材权利归属；上述来源和许可证说明继续适用。


## 新增赛事奖项与标志（2026-10-29，本地未发布）

- 亚冠二级联赛正式赛事标志：本地 competition-logos/afc-two-official.png，从亚足联官方2024/25赛程PDF页首渲染提取，未重新设计。来源：https://assets.the-afc.com/2024-25_ACL_Two/Downloads/AFC-Champions-League-Two-Match-Schedule-%28upd-10-Oct-2024%29.pdf 。标志权利属于原权利方，不代表官方授权或背书。
- 亚冠二级联赛冠军杯与最佳球员奖：分别依据亚足联官方杯型公布照片、Caio Lucas获奖照片制作漫画奖杯及完整领奖场景，属于艺术化表现，并非尺寸精确复刻。原画与核对记录保存在本地项目artifacts/continental-title-entries。赛事标志作为独立UI标识显示，不冒充实物奖杯刻印。
- 冠军杯照片来源：https://www.the-afc.com/en/club/afc_champions_league_two/news/dazzling_new_acltwo_trophy_unveiled.html
- 最佳球员奖照片来源：https://www.the-afc.com/en/club/afc_champions_league_two.html/news/sharjahs-caio-lucas-named-mvp


## 亚冠挑战联赛与列支敦士登杯新增资源（2026-10-30，本地开发）

- afc-challenge-manga-v1.webp与配套完整领奖图：按亚足联官方实物图用内置图像工具制作详细漫画版本。https://www.the-afc.com/en/club/afc_challenge_league/news/challengeleague_trophy_unveiled_ahead_of_highly_anticipated_season.html 。赛事Logo从AFC2026/27正式规程封面原样渲染提取，独立UI标识，不伪造奖杯铭文。
- lie-cup-manga-v1.webp与完整领奖图：参考FC Vaduz官方2025捧杯照，艺术化重建银碗环纹/双柄/木底/红蓝缎带，不宣称尺寸精确。https://www.fcvaduz.li/news/liechtensteiner-cupsieger-2025 。
- 列支敦士登杯Logo（2022/23起）：Hepflo，CC BY4.0，https://creativecommons.org/licenses/by/4.0/ 。https://commons.wikimedia.org/wiki/File:Logo_Liechtensteiner_Cup_2022.png 。VRT2024051310001554。仅缩小转WebP，未重画，不表示原作者背书；旧于该品牌年份的荣誉不显示这一Logo。


## Continental completion artwork sources (2026-10-30, local/unpublished)

- CONCACAF Champions Cup trophy: official maker [Thomas Lyte](https://thomaslyte.com/concacaf-champions-league-trophy-makers/). Modern MVP physical plaque: [CONCACAF2024 awards](https://www.concacaf.com/news/rondon-rodriguez-schulte-earn-2024-concacaf-champions-cup-honors), used from game2023/24, not asserted for older awards.
- CONCACAF Champions Cup wordmark: original embedded image from official2026 competition regulations cover, retained at `artifacts/continental-completion/award-references/ccc-logo-0.png`. Bundled navy source is displayed white using CSS on the dark ceremony; pixels are not redrawn or engraved onto the trophy.
- CFU Club Shield trophy and full manga ceremony: based on [CFU2026 official final celebration](https://www.cfufootball.org/cfu-club-shield/news/mount-pleasant-lift-2026-cfu-club-shield-title/). The verified2026 physical design is used from2026; no claim about older trophy identity. Official white UI logo: https://www.cfufootball.org/media/3qkjh32m/white-club-shield.png .
- Generated illustrations reinterpret physical objects in the established football manga style. Logos retain their original rights holders; local inclusion is not a claim of endorsement or an open licence. Source downloads, original generated PNGs and hashes are retained under `artifacts/continental-completion/`.


### User clarification: physical trophy logos (2026-10-30)

New completion ceremonies no longer add a separate obligatory competition-logo UI block. Logos are appropriate only where verified on the physical trophy; source logo files above are retained for provenance and further physical-model checking. This supersedes the earlier note saying the new CCC wordmark was displayed alongside the ceremony. Existing previously approved award models are unchanged.

### New club crest sources (2026-10-30, local/unpublished)

557 additional local club crests:548 from JoseArroyave/football-logos at pinned commit5ab11fed47427b3003f4b276554491fe683387b1,9 from explicit club-infobox files hosted by Wikimedia. These are match/research counts, not a claim that every missing crest is solved or each era visually approved. Source URLs, original bytes, SHA256 and Wikimedia image-description/licence metadata are retained in `artifacts/continental-completion/crests/applied.json`, `wiki-applied.json` and `imageinfo-*.json`. Existing repository licence remains in `club-badges/LICENSE`; club trademarks and individual Wikimedia file terms retain their own rights. No substitute national/foreign club marks are generated.

Display: existing ClubBadge uses the transparent local image directly, without a badge background frame, plate or white square. Dark surfaces use only the existing contour drop-shadow. Paired colour patches in the research review HTML are comparison surfaces, never new game UI.


## Official-club crest continuation (2026-10-31)

AC Sparta Praha: https://sparta.cz/en/ (official header sparta-logo SVG); Bohemians Praha1905: https://www.bohemians.cz/ (official navigation bohemians_logo SVG); Djurgården Fotboll: https://www.dif.se/ (official /icons/logo.svg). Local display uses transparent raster derivatives of the unchanged official geometry, no added backing plate. Original SVG/SHA, raster derivatives and identity capture retained in artifacts/crest-primary-followup. Club marks belong to their owners; source attribution is not a claim of sponsorship or independent licence. Current official visual identities, not certification of every historical badge era.


## Two official current club crests

FC Zlín (same club as2019 Fastav Zlín), https://www.fczlin.com/klub/informace-o-klubu explicitly provides Logo klubu v PNG. The accepted badge is the current2022 redesign, not a claimed2019 badge. Racing FC Union Luxembourg, https://www.racing-union.lu/ and /histoire, official header linked crest; current official mark,2019 visual era unverified. Local transparent lossless derivatives retain exact source pixels after size reduction; full PNG originals/sourceSHA/page evidence in artifacts/crest-primary-next. Club marks remain their respective owners' identities. No added background plate.

## Main-league crest follow-up (2026-11-02)

- Hammarby IF / Hammarby Fotboll (`swe-hammarby-if`): full transparent HIF crest from the [club's official website](https://www.hammarbyfotboll.se/) and its [512px local identity icon](https://www.hammarbyfotboll.se/icons/icon-512x512.png?v=220179d83663063836fde2b974c578d3). The UEFA 2019/20 club directory corroborates the same Swedish football club and website; the current icon is not certification of every historical crest edition. Display is a lossless 256px WebP, preserving source alpha and visible colours; no backing plate added.
- Montreal Impact (`usa-montreal-impact`, Canada): the club's [official crest launch](https://en.cfmontreal.com/news/montreal-impact-unveils-its-new-logo) identifies its blue shield, four stars, fleur-de-lys, stripes and scarf. The retained [2012–2020 historical SVG](https://assets.footylogos.com/logos/cf-montreal-logo-2012-2020-montreal-impact-footylogos.svg) comes from [FootyLogos.com](https://www.footylogos.com/logos/cf-montreal); credit FootyLogos.com for this source. Original SVG bytes are unchanged. This is the Montreal Impact identity, not the later CF Montreal snowflake/current crest. Team marks remain the property of their respective owners; the repository MIT license does not relicense these additional official marks.
- Both additions use the existing transparent ClubBadge display and dark-surface contour glow. Other downloaded Kuwaiti crests remain research-only after the user's league-scope reduction; they are not registered or bundled as new assets.

### Selected retained-league crests (2026-11-13, local integration)

The following selected real club marks retain the source geometry and colours. Historical-era limitations in the source records remain; a current source identity alone does not certify every historical edition. Club marks remain the property of their respective owners. These are source references, not invented logos or new licences.

- FC Masr (egy-fc-masr, Egypt): [club source](https://en.wikipedia.org/wiki/ZED_FC); [original image](https://upload.wikimedia.org/wikipedia/en/a/ac/FC_Masr_Logo_2016.png).
- Al-Hudood (irq-al-hudood, Iraq): [club source](https://en.wikipedia.org/wiki/Al-Hudood_SC); [original image](https://upload.wikimedia.org/wikipedia/en/3/30/Al-Hedood_SC_Logo.png).
- SC Dnipro-1 (ukr-sc-dnipro-1, Ukraine): [club source](https://www.uefa.com/uefaconferenceleague/clubs/2609193--dnipro-1/); [original image](https://upload.wikimedia.org/wikipedia/commons/9/93/SC_Dnipro-1_Logo.svg).
- Al-Adalah (sau-al-adalah, Saudi Arabia): [club source](https://aladalahclub.com/); [original image](https://aladalahclub.com/assets/club-logo.png?v=007).
- Binacional (per-binacional, Peru): [club source](https://clubdeportivobinacional.com.pe/); [original image](https://clubdeportivobinacional.com.pe/wp-content/uploads/api-football/logos/team_2550_aeba86fe.png).
- Union de Ben Guerdane (tun-union-de-ben-guerdane, Tunisia): [club source](https://www.footylogos.com/logos/us-ben-guerdane); [original image](https://assets.footylogos.com/logos/us-ben-guerdane/us-ben-guerdane-logo-footylogos.svg).
- Ratchaburi Mitr Phol (tha-ratchaburi-mitr-phol, Thailand): [club source](https://en.wikipedia.org/wiki/File:Ratchaburi_Mitr_Phol_logo_2019.png); [original image](https://upload.wikimedia.org/wikipedia/en/4/44/Ratchaburi_Mitr_Phol_logo_2019.png).
- Metallurg (uzb-metallurg, Uzbekistan): [club source](https://pfl.uz/en/club/10); [original image](https://cdn.pfl.uz/club/e55f051b-4561-4ae2-9865-056b2e7044d4-f9e3fe39-c982-4f38-a939-696d4fb5f0d6.svg).
- Difaâ El Jadidi (mar-difaa-el-jadidi, Morocco): [club source](https://www.footylogos.com/logos/difaa-hassani-el-jadidi); [original image](https://assets.footylogos.com/logos/difaa-hassani-el-jadidi/difaa-hassani-el-jadidi-logo-footylogos.svg).
- Nahdat Zemamra (mar-nahdat-zemamra, Morocco): [club source](https://www.footylogos.com/logos/rca-zemamra); [original image](https://assets.footylogos.com/logos/rca-zemamra/rca-zemamra-logo-footylogos.svg).
- York9 (can-york9, Canada): [club source](https://en.wikipedia.org/wiki/Inter_Toronto_FC); [original image](https://upload.wikimedia.org/wikipedia/en/2/2e/York_9_FC_logo.svg).
- Union de Tataouine (tun-union-de-tataouine, Tunisia): [club source](https://www.ftf.org.tn/fr/club/us-tataouine/); [original image](https://www.ftf.org.tn/fr/wp-content/uploads/2015/10/US.-Tataouine.png).
- Croissant Chebbien (tun-croissant-chebbien, Tunisia): [club source](https://www.ftf.org.tn/fr/club/c-s-chebba/); [original image](https://www.ftf.org.tn/fr/wp-content/uploads/2018/10/logo_csch.png).
- Club de Hammam-Lif (tun-club-de-hammam-lif, Tunisia): [club source](https://www.ftf.org.tn/fr/club/cs-hammam-lif/); [original image](https://www.ftf.org.tn/fr/wp-content/uploads/2015/02/CSHL.png).
- Real Garcilaso (per-real-garcilaso, Peru): [club source](https://seeklogo.com/vector-logo/328024/asociacion-civil-real-atletico-garcilaso); [original image](https://images.seeklogo.com/logo-png/32/2/asociacion-civil-real-atletico-garcilaso-logo-png_seeklogo-328024.png).
- Jeju United (kor-jeju-united, South Korea): [club source](https://seeklogo.com/vector-logo/346422/k-league-jeju-united); [original image](https://images.seeklogo.com/logo-png/34/2/k-league-jeju-united-logo-png_seeklogo-346422.png).
- Sangju Sangmu (kor-sangju-sangmu, South Korea): [club source](https://seeklogo.com/vector-logo/434483/sangju-sangmu); [original image](https://images.seeklogo.com/logo-png/43/2/sangju-sangmu-logo-png_seeklogo-434483.png).
- Alianza Petrolera (col-alianza-petrolera, Colombia): [club source](https://seeklogo.com/vector-logo/228224/alianza-petrolera); [original image](https://images.seeklogo.com/logo-png/22/2/alianza-petrolera-logo-png_seeklogo-228224.png).
- CA Independiente de La Chorrera (pan-c-a-i-fc, Panama): [club source](https://seeklogo.com/vector-logo/362557/ca-independiente-de-la-chorrera); [original image](https://images.seeklogo.com/logo-png/36/2/ca-independiente-de-la-chorrera-logo-png_seeklogo-362557.png).
- Real Sociedad (Tocoa) (hon-real-sociedad, Honduras): [club source](https://seeklogo.com/vector-logo/258201/real-sociedad); [original image](https://images.seeklogo.com/logo-png/25/2/real-sociedad-logo-png_seeklogo-258201.png).
- Al-Samawa (irq-al-samawa, Iraq): [club source](https://en.wikipedia.org/wiki/File:Samawa_FC_logo.png); [original image](https://upload.wikimedia.org/wikipedia/en/a/aa/Samawa_FC_logo.png).
- La U Universitarios (UCR historical stable ID) (crc-ucr, Costa Rica): [club source](https://commons.wikimedia.org/wiki/File:Escudo_de_La_U_Universitarios.svg); [original image](https://upload.wikimedia.org/wikipedia/commons/b/bf/Escudo_de_La_U_Universitarios.svg).


### Atlético Ottawa (2020 expansion)

The unmodified transparent SVG for `can-atletico-ottawa` comes from the club’s [official website](https://www.cplsoccer.com/atleticoottawa); the 2020 [CPL identity announcement](https://www.cplsoccer.com/news/cpl-officially-unveils-atletico-ottawa-as-pro-soccer-returns-to-nations-capital) corroborates the Peace Tower, maple leaf, red/white stripes and blue shield. The official mark remains the club owner’s property. No backing plate, recolouring or artificial logo is added. Original bytes/SHA and dated source notes remain in the local project research archive.

### Vancouver FC and FC Supra du Québec (CPL membership updates)

`can-vancouver-fc` uses the unchanged transparent SVG from the [official Vancouver FC header](https://www.cplsoccer.com/vancouverfc). `can-fc-supra` uses a proportional256px lossless WebP derivative of the transparent header PNG from the [official FC Supra website](https://www.cplsoccer.com/fcsupra). Original files, public image URLs and SHA256 are retained in the project research archive. No outside plate, recolouring, invented mark or AI drawing is added. These marks remain their owners’ property; this source attribution is not an assertion of a free licence or complete historical-era verification.

### York club brand eras

The stable club `can-york9` retains its2019–2020 York9 crest. Its2021–2025 York United crest is sourced from [football-logos.cc](https://football-logos.cc/canada/york-united/) and visually corroborated by the [official2020 CPL identity announcement](https://www.cplsoccer.com/article/york-united-football-club-unveils-new-identity). The2026+ Inter Toronto mark comes from the [official CPL club header](https://www.cplsoccer.com/intertoronto). The two new display files are proportional lossless256px derivatives of transparent sources, with no external frame or recolouring; source files/URLs/SHA remain in the local research archive. The official white Inter Toronto variant uses the existing contour hint on light surfaces. Original trademarks remain their owners’ property; attribution does not grant a free licence. Historical names select their corresponding era rather than overwriting the York9 original.
