# Free Video Prompts

[English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

免费、开源的视频提示词，也收录可直接复用的图像提示词。

把一条提示词整段复制，发给 Muse，就可以生成视频。同一文件夹里的 MP4 是这条提示词做出的成品，用来对照画面。提示词和成品都可以免费下载。

这些提示词公开出来，是为了让大家照着学、照着做。只放成片，别人看不到方法。方法放在旁边，才有得学。后面还会继续加：用代码做的视频会连同代码一起放，讲解和教学的片子单独成一类。

## 画面

下面几帧是从成片里截的。点进图片，可以打开那一条的提示词和完整视频。

[![高原公路](images/plateau-road.jpg)](muse-direct/portrait/06-plateau-road)

**高原公路。** 她靠在一辆沾着灰的越野车上，风把头发吹起来，公路弯进远处的山里。

[![中式立领](images/sapphire-collar.jpg)](muse-direct/portrait/02-sapphire-collar)

**中式立领。** 深蓝色立领，头发盘起。头几乎不动，只有眼睛跟着镜头。

[![山河](images/guilin-landscape.jpg)](muse-direct/documentary/08-train-tunnel)

**列车冲出隧道之后。** 河谷、云和一道弯过去的河。加了背景音乐的成片在 [桂林山水](with-audio/guilin-landscape)。

[![马群](images/horses-grassland.jpg)](muse-direct/fpv/05-horses-grassland)

**草原上的马群。** 穿越机贴着水面飞过，夕阳在正前方。

[![暴风雪](images/snow-suv.jpg)](muse-direct/automotive/03-snow-suv)

**暴风雪里的越野车。** 黄灯从雪雾里开出来，松树压满了雪。

[![圣诞老人开迈巴赫](images/maybach-christmas.png)](muse-direct/automotive/04-maybach-christmas)

**圣诞老人开迈巴赫。** 圣诞老人指挥直升机吊运银色迈巴赫，在雪夜屋顶降落。原始视频和提示词在 `muse-direct`，带背景音乐的成片在 [圣诞老人开迈巴赫](with-audio/maybach-christmas)。

## 怎么用

`muse-direct/` 里的片子，都是把提示词交给 Muse 生成的。你可以用同样的办法再做一条。

1. 打开一条片子的文件夹。
2. 打开里面的 `.txt`，把提示词全部复制下来。
3. 把这段提示词发给 Muse，让它生成视频。提示词里如果写了要上传参考图，把同一文件夹里的 `.png` 或 `.webp` 一起附上。
4. 同一文件夹里的 `.mp4` 是这条提示词做出的成品，用来对照时长、镜头、人物和画面。

文件用片子的名字，不再用 1、2、3。渡轮那条是 `ferry-cabin.mp4`、`ferry-cabin.txt`、`ferry-cabin.webp`。

- `.txt` 是提示词，按当时写的原文保存，没有改写
- `.mp4` 是成品，给生成结果做参考
- `.png`、`.webp` 是封面或参考图，不是每条都有。提示词要求参考图时，用这一张

## 图像提示词

`image-prompts/` 里保存图像提示词和对应的生成结果，方便直接比较人物、构图和质感。

- [不同年龄的人物肖像](image-prompts/portrait/age-portraits)：同一套极近距离电影人像提示词，替换年龄、国籍和性别后得到的七组示例。保留真实皮肤、眼睛、毛孔、细小汗毛和自然面部结构。

## 电影人像

这几条都是单人、一镜到底。重点在脸、眼神和很慢的镜头，不靠切镜制造情绪。

- [渡轮船舱](muse-direct/portrait/01-ferry-cabin)：风衣和厚围巾，船舱里的自然光。从中景慢慢推到脸的极近，最后回头看向镜头。
- [中式立领](muse-direct/portrait/02-sapphire-collar)：深蓝色立领，头发盘起。头和身体几乎锁死，只有眼睛轻轻跟着镜头。同一目录里的 `sapphire-collar-with-audio.mp4` 是配过声音的成片。
- [高原公路](muse-direct/portrait/06-plateau-road)：侧身靠在一辆沾着灰的越野车上，目光看向远方，不看镜头。镜头从中景匀速推到侧脸特写。
- [淡淡微笑](muse-direct/portrait/09-gentle-smile)：竖屏。十秒里从平静到自然的浅笑，头基本不动，表情靠眼睛和嘴角完成。需要参考图。
- [克制的情绪](muse-direct/portrait/10-quiet-emotion)：竖屏，脸占满画面。目光从镜头上慢慢垂下去，最后只有一点湿润，不流泪。需要参考图。

## 汽车

- [暴风雪中的红色越野](muse-direct/automotive/03-snow-suv)：山路、大雪、松林。车从远处弯道出来，贴着镜头开过，再驶进雪雾里。提示词把车身、车轮、积雪和跟拍都写死了，避免中途换车、换色。

## 自然纪录

- [夜里的山口](muse-direct/documentary/04-mountain-pass)：一个登山的人顶着风雪往前走。镜头从背后跟拍，绕到侧后方，再抬起来看见闪电和一排雪山。人很小，山很大。
- [列车冲出隧道](muse-direct/documentary/08-train-tunnel)：从车厢里看窗外。隧道灯往后掠，冲出洞口时曝光抬一下，然后镜头穿过车窗，变成沿着河谷飞的航拍。中间没有硬切。

## FPV

- [草原上的马群](muse-direct/fpv/05-horses-grassland)：穿越机贴着水面倒飞，马蹄溅起水花，从两匹马中间穿过，拉高之后看见整群马、浅水和夕阳。一镜到底，没有慢动作。

## 舞台

- [从后台走到台上](muse-direct/stage/07-backstage-to-stage)：三十分钟的分段时序压成一条。化妆镜、整理衣服、穿过通道、在侧幕停一下，灯亮了再走上台。同一个人、同一套衣服，从暗处走到光里。

## 日常

- [雨天窗边的小猫](muse-direct/daily/11-rain-kitten)：竖屏 30 秒，手机前置镜头。女人靠窗抱着一只虎斑小猫，小猫去抓她手腕上的发圈，再爬到肩膀上凑近镜头。窗外在下雨。提示词要求用参考图锁定她的长相，生成时把同目录的 `rain-kitten.webp` 一起发给 Muse。
- [床上逗猫](muse-direct/daily/12-playful-kitten)：竖屏 30 秒，分成三个连续段落。女人趴在床上陪虎斑小猫玩被子、头发和枕头，镜头始终保持近距离手机自拍视角。需要参考图。

## 角色

- [紫色将军](muse-direct/character/purple-general)：约 7 秒。一个穿紫色盔甲的人坐在书桌前写字，后来双手捂住头。片子里有音效。

## 配上声音之后的成片

`with-audio/` 里是已经配过音、或加过背景音乐的成片。这里没有提示词。要自己生成画面，还是去上面的 `muse-direct/` 复制提示词，发给 Muse。

- [同一条合集，横屏和竖屏](with-audio/muse-reel)：内容相同，都带配音。`landscape.mp4` 是 16:9，约 20 秒，几条横屏人像接在一起，里面有高原公路和中式立领。`portrait.mp4` 是同一条放进 9:16，画面上下留黑边。
- [面部特写](with-audio/face-close-up)：竖屏。从目光垂下到浅浅一笑，带配音。
- [桂林山水](with-audio/guilin-landscape)：列车驶出隧道之后的山河，加了背景音乐。画面对应 [列车冲出隧道](muse-direct/documentary/08-train-tunnel) 那条提示词。
- [从后台走到台上](with-audio/backstage-to-stage)：化妆、整理服装、穿过后台，再走到舞台灯光下。画面对应 [从后台走到台上](muse-direct/stage/07-backstage-to-stage) 的提示词。
- [夜里的山口](with-audio/mountain-pass)：登山者在风雪和闪电中的山口前行。画面对应 [夜里的山口](muse-direct/documentary/04-mountain-pass) 的提示词。
- [草原上的马群](with-audio/horses-grassland)：穿越机贴近马群和水面飞行的配乐版。画面对应 [草原上的马群](muse-direct/fpv/05-horses-grassland) 的提示词。
- [床上逗猫](with-audio/playful-kitten)：女人和虎斑小猫在床上互动的配乐版。画面对应 [床上逗猫](muse-direct/daily/12-playful-kitten) 的提示词。

## 之后会加

- `code-generated/`：用代码做出来的视频。成片和生成它的代码放在同一个地方。
- `education/`：讲解、教学这一类。

新的片子按同样的方式加：一个目录，里面是成片和方法。

## 许可

全部内容使用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)，包括以后放进来的代码。

可以下载、观看、学习和转发，请注明出处。不要用于商业用途。
