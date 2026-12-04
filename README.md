# 快背 · 单词记忆 App

快背是一个以「快速过词 + 反复回炉」为核心的单词学习 App。主体是单文件 HTML，安卓端用 WebView 壳打包；在线词书、离线语音包和版本清单放在 GitHub Pages 上。

- 网页版：https://probablygaigai.github.io/Kuaibei/
- 安卓包：仓库根目录 `kuaibei.apk`
- 当前版本：**2.6.1.4 / versionCode 71**
- 安卓签名证书 SHA-256：`7074a37aefbf6ab543c8ac80942c693a37384bca5f19d135cee3635547917349`

## 一、当前功能

### 词书

内置 6 本，安装后即可选择；其中雅思核心词需激活码：

- ATWS 专属雅思核心词汇
- 六级核心词汇
- 六级高频词汇
- 四级高频 500 词
- 四级核心 1500 词
- 雅思同义替换

在线词书 4 本，从 GitHub Pages 目录下载后进入「我的词书」：

- ATWS雅思听力同义替换（108 组）
- ATWS雅思阅读同义替换（131 组）
- 考研红宝书词汇 · 6591词
- 考研高频词汇 · 1426词

在线词书支持搜索、分类筛选、下载进度、完整性校验、更新、删除；正文与学习记录分开保存，删除或更新词书不会清空学习进度。首次下载一本在线词书后，会提醒离线发音尚未下载；下载后的在线词书卡片上会显示「离线发音 · 未下载 / 下载中 / 已下载」并提供下载入口。

### 学习

- **Learn**：选「不熟」「有印象」「记住了」。没记牢的词会在本组最后再次出现，直到记对；点「记住了」后还能改「记错了」，改判后同样回炉。
- **例句与搭配**：点「记住了」后，在确认卡下方展开例句、中文翻译（来源跟在翻译同一行）和常用搭配。内置四本词书 + 在线考研红宝书/考研高频两本，去重后 7415 个词全部覆盖；其中 约 600 个词用影视台词（20 条逐条核实 + 590 个从 App 现有片库匹配），其余为词典例句或少量原创补句，来源会如实标注，不假编片名。内容过长时页面自动下滑，让「下一词」「记错了」进入视野。
- **Review**：英选中、中选英、拼写三种模式。
- **同义替换**：Learn 卡、替换表达详情、词语寻宝、句子拼接；原始表达和替换表达均带音标；句子拼接结果附中文意思。
- **收藏夹**：顶栏明暗模式与设置之间新增金色五角星入口；词汇和同义学习卡、测试卡右上角均可点星收藏，收藏夹按当前词书显示词汇或同义内容。
- **每日打卡**：只有 Learn 完成当天目标才算达成，检测答对不计入；主动退出学习回到主页后才弹提示。连续第 4 天提醒本周还剩三天，第 7 天随机显示一条全勤文案。
- **新一轮**：Learn 学完并掌握整本词书后，完成页出现「开始新一轮」；开始后重置 Learn 和测试状态，保留复习进度，仍按昨天和今天取复习词。
- **复习分组**：设置页可选每轮 20 / 30 / 50 / 100 个词，同义复习按同一分组截断。
- **答题反馈**：普通答对、连对 5 / 10 / 30 / 80 / 100 个、整轮全对分别使用不同文案。
- **题卡进度**：普通复习、拼写复习、同义寻宝和句子拼接题卡顶部显示当前题号 / 总题数。
- **统计**：掌握度、错词本、学习记录、词族/词根视图。
- 拼写答对后停留 0.7 秒自动进入下一题，键盘保持不收起；点「记住了」后按钮立即变「下一词」，卡片下只保留「记错了」；拼写答对后自动跳；答错停在结果页显示正确答案，由用户点「下一题」。

### 离线发音

- 内置词书和在线词书都支持离线语音包，默认走线上音频，用户可在词书卡片上按需下载。
- 语音包按词书分开记账；多本词书共用同一音频文件时按 `bookIds` 记录归属，删一本不影响另一本。
- 删除词书数据时会连带删除该词书的语音包。
- 2.5.8 起安卓端支持后台下载：下载前弹窗询问是否开启，开启后锁屏、切到其他 App 或退出快背都继续下载，通知栏显示进度。
- 网页版没有原生后台下载，浏览器标签关闭后会停。

### 版本更新

- 安卓 App 启动 1.5 秒后静默读取 `version.json`；发现 `versionCode` 更大时弹「发现新版本」，可直接下载安装。
- 同一版本只自动提醒一次；设置页仍可手动检查。
- 网页版每次打开即线上代码，受浏览器缓存影响，可用 `?v=2.6.1.4` 强制取新页面。

## 二、目录结构

```text
Kuaibei/
├── index.html                  # 网页主体，单文件 App
├── version.json                # 安卓更新清单
├── catalog.json                # 在线词书目录
├── kuaibei.apk                 # 安卓安装包
├── books/
│   ├── online_ielts_listening_syn.json
│   └── online_ielts_reading_syn.json
├── audio/                      # 线上音频与语音包清单
│   ├── index.json
│   └── packs/*.json
└── README.md
```

安卓工程在本地单独维护，构建后把 `assets/index.html` 和 APK 同步到网页仓库。

## 三、在线词书格式

`catalog.json`：

```json
{
  "catalogVersion": "1.4",
  "books": [
    {
      "id": "online_ielts_listening_syn",
      "name": "ATWS雅思听力同义替换",
      "short": "ATWS听力",
      "kind": "syn",
      "version": "1.2.0",
      "wordCount": 108,
      "size": 182528,
      "downloadUrl": "books/online_ielts_listening_syn.json",
      "requiresActivation": true
    }
  ]
}
```

同义词书文件：

```json
{
  "schema": "kuaibei.book.v1",
  "id": "online_ielts_listening_syn",
  "version": "1.2.0",
  "format": "syn",
  "wordCount": 108,
  "data": {
    "groups": [
      {"id": 1, "src": "important", "pos": "adj.", "cn": "重要的", "reps": [{"w": "crucial", "cn": "关键的"}]}
    ],
    "sentences": [
      {"gid": 1, "en": "The policy improves safety and reduces costs.", "cn": "该政策提高了安全性并降低了成本。"}
    ]
  }
}
```

普通词书：

```json
{
  "schema": "kuaibei.book.v1",
  "id": "cet4_boost",
  "version": "1.0.0",
  "format": "wordbank",
  "wordCount": 30,
  "data": {
    "w": [["information", "/ˌɪnfəˈmeɪʃn/", "n.", "消息", 0]],
    "r": {}
  }
}
```

校验规则：`schema`、`id`、`format`、`wordCount` 与目录一致；同义书必须有非空 `groups`，普通词书必须有非空 `w`。不合格数据不会进入学习模块，也不会覆盖旧版本。

## 四、本地存储

- 在线词书正文：IndexedDB `kuaibei_online_v1`，对象仓库 `books`，主键 `id`。
- 离线音频：同一数据库的 `audio` 仓库，主键为音频文件 hash；记录包含 `blob`、`bookIds`、`wordKey`。
- 在线状态、下载记录、授权：`localStorage` 键 `kuaibei.online.v1`。
- 学习记录：`localStorage` 键 `kuaibei.book.online.<bookId>`，与词书正文分开。
- 语音包状态：`localStorage` 键 `kuaibei.audioPacks.v1`。
- 当前词书：`kuaibei.currentBook`；已解锁列表：`kuaibei.books.v1`。
- 首次选词书语音包提示：`kuaibei.audioPrompt.v1`，每台设备只提示一次。

## 五、安卓构建

环境：JDK 17 + Android SDK build-tools 34 + platform android-35。

```bash
cd kuaibei-android
bash build.sh
```

构建脚本会：

1. 用 `aapt2` 编译资源、链接 Manifest；
2. 编译 `MainActivity`、`ApkProvider`、`AudioPackService`；
3. 用 `d8` 生成 dex，写入 APK；
4. `zipalign` 后用 `kuaibei.keystore` 签名；
5. 输出 `快背.apk`。

安卓端关键文件：

- `MainActivity.java`：WebView、版本检查、语音包后台下载桥接、权限跳转。
- `AudioPackService.java`：前台服务下载语音包，写 `manifest.json / map.json / progress.json`，通知栏进度。
- `AndroidManifest.xml`：`versionCode 66`、`versionName 2.6.0.8`，声明 `FOREGROUND_SERVICE_DATA_SYNC`、`POST_NOTIFICATIONS`、`WAKE_LOCK` 等权限。

## 六、发布

每次发版需要同步：

1. 网页 `index.html` 里的 `APP_VERSION`、`APP_NEWS`。
2. `version.json` 的 `versionCode`、`versionName`、`changelog`。
3. 安卓 `AndroidManifest.xml` 的 versionCode 66 / versionName 2.6.0.8。
4. `assets/index.html` 与网页 `index.html` 保持一致。
5. 重新构建 APK 并把 `kuaibei.apk` 放到网页根目录。

只改网页文案或目录时，通常只需覆盖 `index.html`、`version.json`、`catalog.json`、`kuaibei.apk`；`audio/` 和 `books/` 没改就不动。

## 七、已知限制

- 2.5.9 已移除系统 TTS，发音只走离线语音包和线上 MP3；没有可用音频时会保持静音。
- 2.5.8 的原生后台下载已编译进 APK，但还需要在真实安卓机上点验锁屏、切后台和系统清理场景。
- 系统设置里「强制停止」会中断后台下载；部分国产系统清理后台也可能杀掉服务。
- 网页版没有原生安装包更新弹窗，也没有后台下载；浏览器缓存可能导致旧页面。
- 网页版和安卓端都不再调用系统 TTS；如果某个词没有语音包也没有线上 MP3，点发音只会提示，不会朗读。
- 安卓 App 内线上音频固定从 GitHub Pages 读取；2.5.9.1 已修复原先相对路径指向 APK 内部导致线上语音无声的问题。
- 在线词书激活码校验在前端完成，不能作为正式版权/付费保护；正式发布应改为服务端校验。
- 首次从 2.5.6 升级到 2.5.7 时，启动更新检查尚未内置，需要手动安装一次；从 2.5.7 起才会自动弹更新。
