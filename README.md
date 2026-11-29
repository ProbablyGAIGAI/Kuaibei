# 快背 2.5.0 · 在线词书系统说明

## 一、本次新增内容

1. 「词书」页新增三个分区：**我的词书 / 在线词书 / 下载管理**，没有新增底部 Tab，仍沿用原有四栏导航。
2. 本地词书继续内置、免下载；在线词书通过目录展示，下载后进入「我的词书」，和本地词书使用同一套 Learn、Review、检测、统计流程。
3. 在线词书支持搜索、分类筛选、作者、简介、词数、文件大小、版本、获取方式展示。
4. 下载状态覆盖：未下载、下载中、下载失败、已下载、有新版本、本地内容缺失。
5. 下载/更新/删除都有明确反馈；下载失败会显示原因并保留重试按钮。
6. 在线词书正文存放在 IndexedDB，学习记录单独存放在 localStorage，更新、删除、重新下载不会无故清空学习记录。
7. 预留激活码界面、授权状态、有效期、已授权列表；当前为前端模拟验证。
8. 预留作者、发布者、发布时间、审核状态、分享/授权信息等共建词书字段。
9. 当前版本号：**2.5.0**；更新提示仍是底部单条轻提示，没有恢复大段更新弹窗。

## 二、当前已实现与模拟功能的区别

### 已真实实现（本地层面）

- 三个词书分区、在线目录展示、搜索和分类筛选。
- 下载进度、完整性校验、IndexedDB 保存、刷新后恢复。
- 下载失败状态与重试。
- 更新检查（目录版本高于本地版本时显示「有新版本」）。
- 更新时先下载和校验，成功后才替换旧内容；失败不覆盖旧数据。
- 删除在线词书内容，保留词书目录信息与学习记录；删除后可重新下载。
- 在线同义词书与在线普通词书的学习 / 检测链路。
- 纯前端的模拟激活码验证和授权有效期展示。

### 当前为模拟 / 未接真实服务器

- 在线目录来自代码内的 `ONLINE_MOCK_CATALOG`，不是真实 HTTP 目录。
- 免费词书的「下载」是本地模拟数据生成和 IndexedDB 写入，不是从服务器下载。
- 教师共享词书的激活码只接受 `DEMO-` 开头的演示码，有效期由前端加 180 天，不具备真实授权安全性。
- 没有真实账号、支付、审核后台、词书投稿、服务器端权限校验。

页面和文档中已明确写出「模拟目录 / 模拟下载 / 前端模拟验证」，不会把模拟数据伪装成真实线上数据。

## 三、数据结构

### 1. 在线目录（未来服务器返回）

```json
{
  "catalogVersion": "1.0",
  "books": [
    {
      "id": "ielts_synonyms_400",
      "name": "雅思同义替换400组",
      "short": "同义替换",
      "author": "官方",
      "category": "IELTS",
      "kind": "syn",
      "description": "雅思写作高频同义替换表达",
      "wordCount": 400,
      "version": "1.0.0",
      "size": 300000,
      "downloadUrl": "books/ielts_synonyms_400.json",
      "requiresActivation": false,
      "releaseNote": "首版",
      "publisher": "",
      "publishedAt": "",
      "auditStatus": ""
    }
  ]
}
```

### 2. 词书内容文件

同义词书：

```json
{
  "schema": "kuaibei.book.v1",
  "id": "ielts_synonyms_400",
  "version": "1.0.0",
  "format": "syn",
  "wordCount": 400,
  "data": {
    "groups": [
      {"id": 1, "src": "important", "pos": "adj.", "cn": "重要的", "reps": [{"w": "crucial", "cn": "关键的"}]}
    ],
    "sentences": []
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

校验规则：`schema`、`id`、`format`、`wordCount` 与目录一致，同义书必须有非空 `groups`，普通词书必须有非空 `w`；不合格的数据不会进入学习模块。

### 3. 本地存储

- 在线词书正文：IndexedDB `kuaibei_online_v1`，对象仓库 `books`，主键 `id`。
- 每条记录：`{id, meta, payload, version, savedAt, source}`。
- 在线状态与授权：`localStorage` key `kuaibei.online.v1`，包含 `downloads / access / failures / catalogVersion / lastChecked`。
- 学习记录：`localStorage` key `kuaibei.book.online.<bookId>`，与词书正文分开。
- 同义检测记录：`kuaibei.syn.<bookId>`，不同同义词书独立。
- 当前词书：`kuaibei.currentBook`；解锁列表：`kuaibei.books.v1`。

## 四、下载、更新、删除流程

### 下载

检查网络/目录地址 → 读取或生成词书数据 → 显示进度 → 校验格式和词数 → 写入 IndexedDB → 更新下载元信息 → 开放学习入口。

失败时：记录 `failures`，显示错误原因；不写入不完整数据；不影响其他词书和已有学习记录。

### 更新

目录版本高于本地版本时显示「有新版本」。更新流程：

1. 下载新版完整数据；
2. 校验；
3. 写入新的 IndexedDB 记录；
4. 写入成功后才替换内存内容和元信息；
5. 保留学习记录。

**下载或写入失败不会覆盖旧版本。** 当前正在学习/检测时，更新会被阻止并提示先退出。

### 删除

- 弹窗确认；
- 删除 IndexedDB 中的词书正文；
- 删除 `downloads` 元信息，保留目录项；
- 保留 `kuaibei.book.online.<id>` 学习记录；
- 删除后恢复为「未下载」，可重新下载后继续原进度；
- 内置词书不提供此删除入口。

## 五、如何接真实服务器

所有地址集中在主脚本顶部的 `ONLINE_CONFIG`：

```js
var ONLINE_CONFIG = {
  mode:'remote',                 // 从 mock 改为 remote
  serverBase:'https://your-domain.com/kuaibei',
  catalogUrl:'',                 // 留空用 serverBase + /catalog.json，或填完整地址
  activationUrl:'',              // 例如 serverBase + /activation
  requestTimeout:15000,
  mockPrefix:'DEMO-',
  mockVersion:'1.0'
};
```

需要修改/确认的位置：

1. `ONLINE_CONFIG.mode` 改为 `remote`。
2. `catalogUrl` 或 `serverBase` 填真实目录地址。
3. `activationUrl` 填真实激活码验证接口。
4. 服务器返回的目录结构要和上面的 `catalog.json` 一致；`downloadUrl` 可以是相对路径或绝对 URL。
5. 词书内容文件的 `data` 结构要和 `format` 对应。
6. 真实环境需要处理 CORS、HTTPS、缓存策略和下载超时。
7. 激活码必须由服务器验证，返回 `{valid:true, expiresAt, token}`；不要把真实密钥、真实码表或敏感校验逻辑写进 HTML。

相关代码位置（按函数名查找）：

- `ONLINE_CONFIG`：服务器地址、超时、模拟前缀。
- `onlineLoadCatalog()`：读取目录。
- `onlineFetchPayload()`：真实模式下载词书 JSON。
- `onlineVerifyActivation()`：真实模式 POST 激活码。
- `onlineStatus()` / `onlineDownloadBook()` / `onlineDeleteBook()`：状态、下载、更新、删除。

## 六、测试记录

已在浏览器中验证：

- 首次打开页面无 JS 页面错误；
- 在线目录 3 本、分类筛选和搜索；
- 免费词书下载、进度条、下载完成后出现在「我的词书」；
- 下载失败显示原因，重试后成功；
- 教师共享词书激活、首次下载、显示「有新版本」、更新到 1.1.0；
- 刷新后下载状态和版本保持；
- 在线同义词书切换、Learn 卡、原始表达词性、替换表达详情；
- 在线普通词书下载、切换、Learn；
- 删除在线词书后学习记录保留，重新下载后掌握进度恢复；
- 本地普通词书和本地同义词书的切换、Learn、检测入口正常。

当前模拟下载默认成功；失败路径通过临时故障注入验证过界面和重试，临时测试代码已移除。

## 七、已知限制

- 当前没有真实在线服务器，在线目录和下载是演示数据。
- 纯 HTML 的激活码验证只用于演示，不能作为正式版权/付费保护。
- 尚未实现真实词书投稿、审核后台、支付、账号体系。
- 删除只清理在线词书正文和下载元信息，不清理用户学习记录；这是有意设计。
- IndexedDB 不可用时会降级到 localStorage，并在界面提示「兼容降级」。

## 八、交付文件

- `快背.html`：完整单文件 App（2.5.0），可直接在浏览器打开。
- 本说明文档：功能、数据结构、模拟/真实边界和服务器接入位置。
