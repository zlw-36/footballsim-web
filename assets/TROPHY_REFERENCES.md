# 奖杯造型参考与实现范围

## 当前插画版（2026-10-02）

用户提供的英超举杯与金童奖捧杯图为共同画风参考，当前改为逐赛事/逐奖项的完整漫画插画，人物直接握住对应杯体或底座。荣誉室细节取自同一插画的奖杯区域；界面不再把简单矢量杯型叠在空手人物前。

映射见 `data/award-scenes.json`，逐图造型说明见 `scripts/award-art-prompts.json`。英超与金童奖使用用户提供的两张图；其余以赛事真实杯型为基础进行漫画化创作。部分小赛事的雕刻细节属于艺术化处理，未逐尺寸验证。助攻、最佳阵容、部分联赛/俱乐部个人奖项没有统一官方实物，采用明确的游戏奖座设计。原创精选赛事和生涯纪念奖也不声称为现实赛事。

可旋转三维模型仍未实现。下表记录上一版 SVG 修正所用的官方参考，继续用于核对插画的材料和轮廓；旧 SVG 保留作未识别历史荣誉的回退，不代表当前主要展示效果。

## 官方造型参考

更新：2026-10-02。游戏实现位于 `components/AwardTrophyArt.tsx`，为本地二维 SVG，荣誉室与领奖画面共用。下列链接用于核对形状和材料，未下载或复制来源照片。

| 荣誉 | 官方参考 | 本轮修正 |
| --- | --- | --- |
| 英超冠军 | [Premier League：奖杯介绍，2019](https://www.premierleague.com/en/news/1214010) | 银色杯身、金色冠顶与狮形把手细节、绿色石纹底座；取消未经球队匹配的红蓝绶带。狮子雕刻仍为简化轮廓。 |
| 德甲冠军 | [Bundesliga：Meisterschale](https://www.bundesliga.com/en/bundesliga/news/title-meisterschale-explainer-champions-bayern-munich-leverkusen-dortmund-32100) | 改成正面银盘、同心刻线与绿色宝石，取消碗形杯身。按 2019 基准呈现内外两组宝石，不套用该介绍中 2026 年新增外圈；小支架仅为游戏陈列。 |
| 荷甲冠军 | [KNVB：足球介绍资料](https://www.knvb.nl/downloads/sites/bestand/knvb/22873/spreekbeurtpakket-voetbal-knvb) | 银色冠军盘，浅浮雕与环形刻线，取消有高底座的碗形结构。 |
| 意甲冠军 | [Juventus：2018/19 冠军奖杯展示](https://www.juventus.com/en/news/articles/captain-chiellini-and-barzagli-deliver-the-scudetto-trophy) | 改成金色无把手杯身、收窄杯腰与黑色底座；不是银色双耳杯。 |
| 世界足球先生 | [FIFA：The Best 奖杯](https://inside.fifa.com/en/news/the-trophy) | 银色旧式皮球纹路、细长杯柱和黑色底座，独立于游戏普通最佳球员塑像。 |
| 法甲冠军 | [LFP：2020 年联赛视觉介绍](https://www.lfp.fr/article/ligue1-uber-eats-ligue2-bkt-nouvelle-saison-nouvelle-histoire-nouvelle-identite) | 采用当时的 Hexagoal 六角外形，中央圆形镂空；取消球体和长杯柱。没有使用后来推出的新奖杯。 |
| 瑞士联赛冠军 | [Swiss Football League：奖杯历史](https://sfl.ch/de/pokal-geschichte) | 保持 2016 年起的金色材料方案；本轮只改善材质，精确杯体轮廓仍待进一步重绘。 |

## 上一版 SVG 的边界（已被对应插画替代）

- 所有杯型使用反射渐变、细边缘高光和投影；球体使用径向光照。并非三维建模或写实摄影。
- 金靴改为低帮足球鞋；金球底座改为不规则金属矿石结构；青年奖座改为踢球人物；属于风格化手绘 SVG，细节不等于官方实物。
- 其余国内杯赛、土耳其/比利时/奥地利/中超等联赛，以及部分洲际和国家队赛事仍采用简化杯型。对应关系存在，但不得声称所有实物模型均精确复刻。
- 欧洲/美洲/亚洲精选联赛与相应精选杯、生涯里程碑是游戏原创模型。
- 预览列出 72 个展示项，不代表 72 套互不复用的几何模型。15 类个人奖项中同类荣誉可以共享奖座；是否获奖和次数只取真实 Award 数据。
- `@resvg/resvg-js` 仅为开发预览渲染依赖；运行中的游戏直接显示 SVG，不需要该渲染器或外部服务。


## 澳大利亚赛事补充（2026-10-30）

- A-League联赛积分冠军使用Premiers’ Plate，不与Grand Final环形冠军奖杯混用。真实来源：https://aleagues.com.au/news/perth-glory-claim-their-first-hyundai-a-league-premiership/ ；2019参考实物照片：https://aleagues.com.au/news/glory-become-latest-club-reach-unique-premiers-plate-milestone/ 。
- A-League赛季最佳球员使用Johnny Warren银质奖章/金色吊绳，不与Joe Marston决赛最佳混用。奖项官方说明：https://footballaustralia.com.au/johnny-warren-medal ；2019实物领奖参考：https://www.goal.com/en-ae/news/dolan-warren-awards-2019-all-the-winners-as-roy-krishna-clinches-the-johnny-warren-medal/1gqyb0x4milpb1h6y3ni9lsnwu 。
- Australia Cup冠军分旧FFA CUP版（2019—2021）与2022起更名版。官方实物设计：https://australiacup.com.au/news/story-behind-westfield-ffa-cup-trophy-design ；当前实物照片：https://footballaustralia.com.au/news/hahn-secures-naming-rights-australia-cup-landmark-new-partnership 。
- 本地展示为新绘漫画化奖杯与完整领奖场景，原始新闻照片仅作项目研究参考，不随游戏打包；刻字/细节为艺术化表达，并非实物或商标精密复刻。只在实物有依据时绘制杯上标记，不强加独立赛事Logo。


## 南美杯、美职联奖盘与加拿大锦标赛补充（2026-10-31）

- 南美杯冠军：CONMEBOL2020官方规程封面 https://www.conmebol.com/wp-content/uploads/documents/SUDAMERICANA-2020-port.pdf 及官方2025实物照片 https://gol-cdn.conmebol.com/sites/default/files/2026-07/Lanus%20Sudamericana%202025.jpg 。银色星形球面、金色赛事横环、双弧立柱、小南美洲徽章和黑色铭牌底座；仅冠军，非个人最佳。
- MLS常规赛冠军：Supporters’ Shield，来源 https://www.mlssoccer.com/news/what-supporters-shield 及 https://www.fccincinnati.com/news/everything-you-need-to-know-about-fc-cincinnati-winning-the-supporters-shield 。完整银色圆盘、足球拼片外圈、中央V形与星，区别于MLS Cup季后赛冠军和联赛MVP。
- 加拿大锦标赛冠军：Voyageurs Cup，来源 https://news.canadasoccer.com/vancouver-whitecaps-fc-win-the-2023-canadian-championship 。银色双耳酒桶杯、红缎带与多层黑色橡木底座上的银色枫叶年牌，区别于CPL联赛奖盾和George Gross赛事MVP。
- 以上均为按实物参考新绘的详细漫画对象与完整领奖场景，使用内置图像工具，透明WebP物件与本地配对场景；雕刻和纹理为艺术表达。官方照片仅作研究，不随游戏打包；没有强制独立Logo模块。来源、原画和SHA留在E盘artifacts/completion-before-release。本条不表示其它新增赛事或共享个人奖已全部核实。


## 美国公开杯现代奖杯补充（2026-10-31）

- Lamar Hunt U.S. Open Cup：美国足协2019夺冠实物照片 https://www.ussoccer.com/stories/2019/08/atlanta-united-and-the-making-of-history 。采用当时球员实际领取的细长带盖银色双耳杯、圆柱黑底座与银色铭牌上的单色足协盾标，不使用已退役陈列的Dewar木底杯，也不把MLS冠军或金靴奖混为同款。
- 透明物件与完整漫画领奖使用内置图像工具按实物参照新绘，本地WebP；细节为艺术化表达，原图/参考/SHA在artifacts/completion-before-release。Logo仅在实物底座，不加独立品牌块。官方照片只作研究，不打包。


## 挪威联赛冠军杯补充（2026-10-31）

- Eliteserien冠军采用NFF2019官方Molde领奖实物：https://www.fotball.no/turneringer/eliteserien/2019/slik-endte-eliteserien/ ，杯形细节参照2012发布、2013更新的实物近照：https://www.aftenposten.no/sport/fotball/i/wPvPOA/denne-blir-det-umulig-aa-vinne-til-odel-og-eie 。高挑开口银杯、收腰短颈、长方折线式双柄、短银颈及喇叭形全银足，杯前保留实物上的红蓝NFF组合标识；不是挪威杯Kongepokalen、二级联赛冠军或联赛MVP。
- 内置图像工具生成详细漫画透明物件与完整领奖场景，首稿杯口贴边已拒绝并留原图，最终修正完整杯口和留白。原照片只作研究不打包；图像/来源/SHA在artifacts/completion-before-release，雕刻/图案为艺术化表达。
- 新的队徽/奖杯预览同样不加个别矩形底板或对比色块，日夜使用整页背景；实际荣誉按钮及队徽仍背景透明、无边框/底板，必要轮廓对比只沿徽章图形。


## Allsvenskan champion — Lennart Johanssons Pokal (2026-10-31)

Swedish FA primary physical specification: https://www.svenskfotboll.se/landslag/media/pressbilder--logotyper/pokalinfo-sm-herr/ (sterling silver925, circa600mm, sphere circa200mm, awarded since2001). Physical-shape reference: photographer Anders Henrikson, https://www.flickr.com/photos/anders-h-foto/16704417047/ ; reference photograph retained for research only, not bundled. Official2019 club ceremony context: https://www.dif.se/nyheter/2019/ladda-upp-dina-guldfilmer-har . Our local manga object and matching complete ceremony use the football sphere, rectangular column and oval loop handles; neutral silver material despite warm lighting in research photo. No added standalone competition/club logo, no display plate. Applies only Allsvenskan league champion from game's2019 start; not Svenska Cupen, Superettan or personal awards. Exactly one canonical scene: safe-layout revision, while cropped draft remains only under artifacts.


## Danish Superliga and Croatian HNL champions (2026-11-01)

Danish DM-pokalen: official FC Copenhagen portrait https://www.fck.dk/en/node/27037 identifies sterling silver and physical DBU engraving, round-bellied neck with long handles; shape corroborated by official2022/2024 presentations in artifacts/next-league-trophies/REPORT.md. Croatian HNL hourglass: official2019 https://hnl.hr/news/20024/dinamo-slavi-ligaski-trofej-sjajna-sezona/ and official2025 https://hnl.hr/news/29498/trofej-za-prvaka-supersport-hnl-a-stize-na-slavlje-helikopterom/ show angular gold/silver-coloured faces, braided waist, attached checker crest and physical black pedestal. This is not the separate Croatian cup Sun. Alloy and uninterrupted yearly engraving details are not certified. Research photos are not bundled. Both models pair with their own complete manga ceremony and match only their league champion from2019, no other cup/personal award.

Latest final user preference: fixed years/edition dates and dated winner rows are not rendered into trophy art. The selected Croatian object and scene reuse existing undated versions; dated trials are unselected archives, not extra trophy models. Existing EURO undated canonical assets remain unchanged.


## Polish and Finnish cup champions (2026-11-01)

Polish Cup: official Polish FA 2019/20 final photograph and report https://www.laczynaspilka.pl/biblioteka/mecze/cracovia-lechia-gdansk-32-pd-24072020 . Tall open silver cup with arched handles and round silver foot; not the Ekstraklasa league champion or a personal award. One canonical object and one matching ceremony; the unselected crop trial stays outside public/dist. Later annual shape continuity is not independently certified.

Finnish men's Suomen Cup: Antero Nyman memorial trophy, official full-object photograph https://www.veikkausliiga.com/uutiset/2026/08/21/antero-nymanin-muistopalkinto-kiertaa-finalistien-kotiotteluissa-ennen-suomen-cupin-huipennusta ; 2019 final https://www.veikkausliiga.com/uutiset/2019/06/15/ilves-on-suomen-cupin-mestari-2019 . Federation/league evidence of use in 2019-2023 is retained in artifacts/award-source-ready/REPORT.md; it is not uninterrupted yearly certification. Ornate silver lidded cup, finial, sculpted visible handle and round physical foot, not the league championship. Exactly one object and one complete ceremony; the latter uses contain fitting to preserve the complete image, without generating a crop alternative.

Both are original detailed manga interpretations with neutral silver reflections, no fixed dates or dated winner rows, and no external display table or backing plate. Original news photographs are research references and are not bundled. Not models for women's competitions, qualifiers or individual honours.

## Ekstraklasa champion, 2026/27 design

League presentation of the anniversary trophy: https://ekstraklasa.org/100-lecie/aktualnosci/ekstraklasa-rozpoczyna-obchody-stulecia-rozgrywek-ligowych-nowe-logo-pilka-ekstraklasa-pro-i-jubileuszowe-trofeum-mistrza-polski-zaprezentowane-przed-sezonem-2026-27/ . Research photographs and the earlier design are documented in artifacts/award-next-sources/REPORT.md. The silver eagle, raised wings, ball and attached round foot are represented in one manga object and matching complete ceremony; fixed dates, dated winner rows and an external plinth are excluded. The original research photographs are not bundled. This model applies only to the league champion from the 2026/27 performance season. The earlier 2019–2025 trophy remains unrepresented; later redesigns are not certified. Not the Polish Cup or a personal award.

## Swedish men's cup champion

Gustaf VI Adolfs pokal: Malmö FF's labelled 2024 trophy photograph https://www.mff.se/nyheter/100-matcher-i-himmelsblatt-for-gabriel-busanello-2025-05-31/ shows the complete cup; its history identifies the 2024 Svenska Cupen win https://www.mff.se/om-malmo-ff/historik/historik-herrlaget-2020-2024/ . Its cup identity is distinguished from the league trophy at https://www.mff.se/nyheter/cupextra-i-mff-shopen/ . Federation and partial 2019 evidence are recorded in artifacts/swedish-cup-source-348/REPORT.md and artifacts/award-next-sources/REPORT.md. The 2019 visible body and crowned monogram match, but the top is cropped and year-by-year continuity has not been established. The static model from 2019 is based on the 2024 angle, not a certification of every year's details or future appearance. One manga object and matching complete ceremony; no fixed dates, dated winner rows or external display stand. Research photos are not bundled. Not Allsvenskan, women's cup, qualifiers or personal awards.


## Premier/LaLiga Player of the Season correction (2026-11-02)

User reference images were retained privately in artifacts/player-trophy-review-355. Premier Player of the Season is represented by its cyan/purple circular cylinder, not the former flat-sided block; official example https://www.premierleague.com/en/news/4662427/fernandes-wins-ea-sports-player-of-the-season-award . LaLiga official2023/24 Player of the Season source https://www.laliga.com/en-GB/news/bellingham-michel-lamine-yamal-and-jesus-areso-win-the-laliga-awards-presented-at-a-joint-ceremony-with-the-kafd-globe-soccer-european-awards and the supplied Real Madrid-credited photograph identify a white upper body, metal collar and white physical base. The latest user proportion correction is shorter/wider, not the rejected trumpet or tall thin draft; an unverified old flower logo is omitted. These physical examples do not certify every historical edition; the game keeps one representative stable identity per award. Each object is paired with one revised existing manga ceremony, with no added year/winner or external plate. Original news/user photos are references only, not bundled. Old aliases resolve to current selected assets and are excluded from production copies.


## CPL team-honour identities (2026-11-14; artwork not selected)

CPL regular-season recognition begins in2022; the physical CPL Shield was introduced in2023. North Star Shield is the2019–2022 playoff prize, replaced by North Star Cup in2023. Sources: https://www.cplsoccer.com/article/canadian-premier-league-announces-plans-to-recognize-regular-season-champions ; https://www.cplsoccer.com/article/canadian-premier-league-announces-new-trophies ; https://www.cplsoccer.com/article/canadian-premier-league-unveils-the-north-star-shield ; https://www.cplsoccer.com/article/cpl-unveils-north-star-cup-trophy-for-playoff-champions .

No object/ceremony is registered in this batch. Pending: one selected detailed manga pair each for North Star Shield, North Star Cup and CPL Shield.2022 recognition gets no invented separate physical model. New explicit phase evidence resolves these IDs; unmarked legacy medals are not retroactively classified. Keep original natural metal reflections, no external backing plate, no fixed year or winner engravings and no forced logo. Identification is not physical-image approval.
