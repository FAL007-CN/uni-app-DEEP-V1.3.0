<div align="center">

# DEEP · 数字生活

**uni-app（Vue 3）写的「数字生活」实训 App —— 13 个页面、27 个接口、5 个 tab，外加一个真的会查后端的 AI 助手**

[![uni-app](https://img.shields.io/badge/uni--app-Vue%203-42B883?style=flat-square)](https://uniapp.dcloud.net.cn/)
[![Platform](https://img.shields.io/badge/platform-Android%2010.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#)
[![HBuilderX](https://img.shields.io/badge/HBuilderX-5.39-4B8BF5?style=flat-square)](https://www.dcloud.io/hbuilderx.html)
[![Version](https://img.shields.io/badge/version-1.3.0-informational?style=flat-square)](#)
[![Source](https://img.shields.io/badge/download-7z%2016.1%20MB-orange?style=flat-square)](https://github.com/FAL007-CN/uni-app-DEEP-V1.3.0/raw/main/DEEP-uni-app-V1.3.0.7z)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

</div>

---

## 📖 项目简介

「数字生活」是一个面向**时代楷模 / 英雄故事 / 公益活动 / 学习心得 / 数据分析**的手机应用。最早是 mui + 原生 HTML/CSS/JS 写的，这一版把它完整移植成 **uni-app（Vue 3）工程**，接口仍用原来那套后端，另外加了一个能真的调用后端接口的 **AI 问答助手**。

- **13 个页面、底部 5 个 tab**，页面与接口一一对应，没有「点进去是空的」占位页；
- **27 个接口只走一个出口**——`utils/request.js`，页面层只 `try/catch`，不碰 `uni.request`；
- **图表不依赖 ECharts**——`components/dl-chart` 用 canvas 手绘柱状图 / 折线图 / 饼图；
- **AI 三层兜底**——能连大模型就连，不能用就查真接口，再不行也不会白屏；
- **能打成 APK**——`android/` 里是一层 WebView 外壳 + 一键打包脚本，不用 DCloud 账号。

## 🗂️ 源码在哪

这个仓库根目录**只有 4 个文件**，源码在压缩包里：

| 文件 | 大小 | 是什么 |
| :--- | :--- | :--- |
| `DEEP-uni-app-V1.3.0.7z` | 16,876,880 B（约 16.1 MB） | **完整工程**：源码 + Android 壳 + 3 份讲义 + 33 张截图 |
| `项目说明.txt` | 23,588 B | 逐目录说明：每个文件干什么、27 个接口清单、AI 三层、打包、已知限制 |
| `README.md` | 本文件 | 项目总览 |
| `LICENSE` | 1,066 B | MIT |

> 解压后得到 `DEEP-uni-app-V1.3.0/`，**本文里所有相对路径都是相对这个目录说的**。
> 包里带 `docs/`（讲义与截图约 23.8 MB），所以压缩包比纯源码大不少。

## ✨ 功能特性

| 模块 | 说明 |
| :--- | :--- |
| 🔐 登录 | 账号 / 手机号双 Tab 登录；登录页已预填测试账号，点「登 录」即可；自定义导航栏 |
| 🏠 首页 `[tab]` | 轮播图 + 功能宫格 + 楷模新闻流，支持下拉刷新 |
| 🎖️ 楷模列表 | 分页列表，图左文右的新闻行 |
| 🏅 英雄故事 | 列表 → 详情（正文 + 评论分页） |
| 🌟 身边英雄 | 独立列表页，从首页宫格进入 |
| 🤝 公益活动 `[tab]` | 活动列表 → 详情 → 报名，报名成功后人数与状态同步刷新 |
| ✍️ 学习心得 `[tab]` | 学习感言（发表 / 删除）+ 学习历史 + 笔记增删改查（按 `noteId` 定位） |
| 📊 数据分析 `[tab]` | canvas 手绘三张图：评论按月柱状图、阅读按月折线图、图书类型饼图 |
| 🤖 AI 助手 `[tab]` | 流式输出 + **11 个工具真查后端**；没填 Key 自动切「本地数据模式」，数字照样是真的 |
| 💝 物资捐赠 | 捐赠记录卡片列表 |
| 👤 个人中心 | 看资料、换头像（上传）、退出登录；**不在 tab 里**，从各页右上角人像图标进（与原版一致） |

## 🧱 技术栈

| 层 | 选型 |
| :--- | :--- |
| 跨端框架 | uni-app（`manifest.json` 里 `vueVersion: "3"`） |
| 语言 | JavaScript（页面用 `<script setup>`）+ SCSS |
| 编译 | HBuilderX 4.56 自带编译器（`plugins/uniapp-cli-vite`，底层 Vite）；**不是** `npm run dev` |
| 移动端外壳 | Android Java + WebView，Gradle 8.13 / AGP 8.13，JDK 21 |
| 网络 | `uni.request` + Promise 封装：拼地址、带 token、401 踢回登录、统一抛错 |
| 图表 | 原生 `canvas` 手绘（`components/dl-chart`），零第三方依赖 |
| AI | 兼容 OpenAI 的 `POST {baseUrl}/chat/completions`；function calling + H5 端 SSE 流式 |

## 📂 目录结构

```text
DEEP-uni-app-V1.3.0/
├─ pages.json                13 个页面 + 底部 5 个 tab + easycom(^dl-*)
├─ manifest.json             应用名 / appid __UNI__DEEP2026 / 权限 / H5 端口 5175
├─ App.vue                   全局样式：所有 .dl-* 公共类（卡片/按钮/表单/遮罩/空状态）
├─ main.js                   Vue 3 入口（createApp 交给框架，不是 app.mount）
├─ uni.scss                  主题变量：$dl-primary = #1e88e5、圆角、字号、语义色
├─ index.html                H5 模板页，只在浏览器版用到
├─ config/
│  └─ index.js               ★ 总开关：BASE_URL / IMG_URL / TIMEOUT / AI / STORAGE_KEYS
├─ api/
│  └─ index.js               ★ 27 个接口函数 + fetchAll() 分页拉全量
├─ utils/
│  ├─ request.js             唯一网络出口：拼地址 / 带 token / 401 踢登录 / 统一抛错
│  └─ ai.js                  ★ AI 引擎：11 个工具 + 模型调用 + 本地兜底
├─ components/dl-chart/      手写 canvas 图表（柱状 / 折线 / 饼）
├─ pages/                    13 个页面（见下表）
├─ static/                   logo + 10 个 tabbar 图标（5 tab × 灰/蓝两套）
├─ docs/                     3 份讲义（Word / PPT）+ 33 张截图，约 23.8 MB
├─ android/                  ★ WebView 外壳 + 一键打包脚本（详见 android/README.md）
├─ build.gradle / settings.gradle / gradle.properties / gradlew(.bat)
│                            根 Gradle 工程：让 Android Studio 直接打开项目根目录就能 Sync
└─ .gitignore                挡掉 apk / jks / signing.properties / unpackage / .idea 缓存
```

| 页面 | 路径 | 说明 |
| :--- | :--- | :--- |
| 登录 | `pages/login/login` | 自定义导航栏，账号 / 手机号 |
| 首页 `[tab]` | `pages/index/index` | 轮播 + 宫格 + 新闻流，下拉刷新 |
| 公益活动 `[tab]` | `pages/activity/activity` | 列表，下拉刷新 |
| 活动详情 | `pages/activity/detail` | 详情 + 报名 |
| 学习心得 `[tab]` | `pages/study/study` | 感言 / 历史双段 + 笔记，下拉刷新 |
| AI 助手 `[tab]` | `pages/ai/ai` | 对话 + 工具标签 + 设置面板 |
| 数据分析 `[tab]` | `pages/analysis/analysis` | 三张 canvas 图 |
| 楷模列表 | `pages/model/model` | 分页列表 |
| 英雄故事 | `pages/hero/hero` | 列表 |
| 英雄详情 | `pages/hero/detail` | 正文 + 评论 |
| 身边英雄 | `pages/around/around` | 列表 |
| 物资捐赠 | `pages/donation/donation` | 列表 |
| 个人中心 | `pages/user/user` | 资料 / 换头像 / 退出 |

## 🚀 快速开始

### 方式 A：HBuilderX（最省事）

```text
1. HBuilderX → 文件 → 打开目录 → 选 DEEP-uni-app-V1.3.0
2. 运行 → 运行到浏览器 → Chrome          # H5 预览，端口 5175
3. 想上真机：手机连 USB → 运行 → 运行到手机或模拟器
```

> ⚠️ **这个工程没有 `package.json`**，是 HBuilderX 标准结构，`npm install` / `npm run dev:h5` 都跑不起来。
> 命令行编译 H5 的正确做法见 `android/build-apk.bat`：设好 `UNI_*` 环境变量，用 HBuilderX 自带的 node 去跑
> `plugins/uniapp-cli-vite/node_modules/@dcloudio/vite-plugin-uni/bin/uni.js`。

### 方式 B：Android Studio（看 APK 效果 / 改原生壳）

```text
1. 用 AS 打开「项目根目录」（不是 android 文件夹），等 Gradle Sync
2. 运行配置选「数字生活_AndroidApp」或「运行到模拟器」，点 ▶
```

> AS 的 Run **不会**重新编译 Vue 页面。改了 `pages/` 里的代码，先双击 `android/sync-pages.bat`，再回 AS 点 Run。

### 演示账号

```text
账号：test01
密码：123456
```

## 📦 构建与打包

双击 `android/build-apk.bat`，四步走：

| 步骤 | 干什么 |
| :--- | :--- |
| `[0/3]` 签名门禁 | 用 `keytool` 真开一次证书，任何一项不对就停，**不白跑编译** |
| `[1/3]` 编译页面 | `uni.js build --platform h5` → `unpackage/dist/build/h5` |
| `[2/3]` 同步页面 | `robocopy /MIR` 盖进 `android/app/src/main/assets/www` |
| `[3/3]` Gradle 打包 | `gradlew.bat assembleRelease` → 复制一份 `android/数字生活-v1.3.0.apk` |

### 签名门禁查什么

| 检查 | 不通过时 |
| :--- | :--- |
| 找得到 `app/deep-release.jks` | 找不到签名证书 |
| 找得到 `app/signing.properties` | 找不到密码文件（并告诉你要写哪四行） |
| 密码能打开证书 | 密码不对，打不开证书 |
| 证书里有 `keyAlias` 这个别名 | 证书里没有别名 xxx |
| `keyPassword` 与 `storePassword` 一致 | 证书是 PKCS12，两个密码必须相同 |

全过之后会打印证书路径、别名、SHA256 指纹，再往下编译。`signing.properties` 就四行：

```properties
storeFile=deep-release.jks
storePassword=你的密码
keyAlias=deep
keyPassword=你的密码
```

> 证书和密码文件都被 `.gitignore` 排除，**仓库里没有**。换电脑时自己补回这两样。
> 只想验证书、不打包：`android\build-apk.bat check`（通过返回 0，被拦住返回 1）。

### 装到设备

```text
android/安装APK到模拟器.bat          # 双击装同目录的 APK，或把任意 .apk 拖到它上面
```

### 两个写死的路径

`build-apk.bat` 开头假设了这两处，装在别处就改这两行：

```bat
set "HX=%USERPROFILE%\Desktop\HBuilderX.4.56.2025031210\HBuilderX"
set "JDK=%USERPROFILE%\.jdks\jdk-21.0.13.1+2"
```

> 项目目录不用改——脚本按自己所在位置推的。
> 退出码：`0` 成功，`1` 门禁没过，`2` 打包失败。

## 🧩 网络层：27 个接口只走一个出口

`utils/request.js` 是**全项目唯一的网络出口**，做四件事：

1. **拼地址**：`BASE_URL + url`，GET / DELETE 的参数自动 `encodeURIComponent` 后拼到 query；
2. **带 token**：`Authorization` 只在这里注入一次，页面永远不用操心；登录接口用 `auth: false`；
3. **401 / 过期踢回登录**：`HTTP 401` 和 `body.code === 401` 两处都判，用一把 `redirecting` 锁保证
   首页并发三四个请求同时 401 时**只跳一次**登录页；
4. **统一抛错**：`fail` 里的 `errMsg` 直接透给页面（断网、域名解析不了、超时都走这条）。

接口清单（`api/index.js`，一个接口一个函数，共 27 个 + 1 个分页工具）：

| 模块 | 函数 | 接口 |
| :--- | :--- | :--- |
| 登录 | `login` / `phoneLogin` / `logout` | `POST /api/login`、`/api/phone/login`、`/logout` |
| 首页 | `bannerList` / `modelList` | `/api/building/banner/list`、`/api/model/list` |
| 英雄 | `heroList` / `heroDetail` / `heroComments` / `aroundList` | `/api/hero/list`、`/api/hero/{id}`、`/api/hero/evaluate/list`、`/api/around/list` |
| 感言 | `testimonialsList` / `addTestimonial` / `delTestimonial` | `/api/testimonials*`（GET / POST / DELETE） |
| 历史 + 笔记 | `historyList` / `addNote` / `updateNote` / `delNote` / `noteDetail` | `/api/history/list`、`/api/history/note*` |
| 公益 | `activityList` / `activityDetail` / `myApplyList` / `applyActivity` | `/api/activity/list`、`/api/activity/{id}`、`/api/activity/apply*` |
| 捐赠 | `donationList` | `/api/donation/list` |
| 分析 | `commentList` / `readBookList` / `readBookTypeList` | `/api/data/comment/list`、`/api/read/book/list`、`/list/type` |
| 用户 | `userInfo` | `/api/common/user/getInfo` |
| 上传 | `uploadFile` | `/common/upload`（multipart，走 `uni.uploadFile` 自己包 Promise） |
| 工具 | `fetchAll` | 无接口，串行翻页拉全量（最多 20 页兜底） |

### 三个踩过的坑

- **登录必须 `auth: false`**：带一个空 `Authorization`，有些后端直接 401，表现为「密码明明对却永远登不上」。
- **后端是 RuoYi 那套**：HTTP 状态码一律 200，真正的结果在 `body.code` 里，连 401 都可能藏在那儿。
- **`DELETE` 带 body 会被代理吞**：所以删除笔记的参数走 query；`studyHistoryId` 这类 `Long` 字段要 `Number()` 转一次，传字符串会 500。

## 🤖 AI 助手：三层，缺哪层都能演示

| 层 | 什么时候 | 怎么答 |
| :--- | :--- | :--- |
| ① 调大模型 | 设置里填了 API Key | 标准 OpenAI 协议，换 `baseUrl` + `model` 就能换家，代码一行不动 |
| ② 调本项目后端（function calling） | 模型觉得要数据 | 真去请求后端接口，结果以 `role: "tool"` 回传，界面上冒小标签（绿点=调用完成） |
| ③ 本地数据模式 | 没 Key / 断网 / 浏览器跨域被拦 | 关键词判断你想问什么，**直接查真接口**，套模板回答；数字都是真的 |

### 11 个工具

| 工具名 | 干什么 | 打的后端 |
| :--- | :--- | :--- |
| `get_banner_list` | 首页轮播标题 | `/api/building/banner/list` |
| `search_model_news` | 楷模新闻（可按关键词筛） | `/api/model/list`（拉 50 条自己筛） |
| `search_hero_story` | 英雄故事 | `/api/hero/list` |
| `get_activity_list` | 公益活动 | `/api/activity/list` |
| `get_my_applications` | 我报了哪些活动 | `/api/activity/apply/list` |
| `get_study_summary` | 学习记录条数 | `/api/history/list` |
| `get_comment_stats` | 评论按月 / 分性别统计 | `/api/data/comment/list`（全量翻页） |
| `get_reading_stats` | 阅读按月 + 图书类型占比 | `/api/read/book/list`、`/list/type` |
| `get_donation_list` | 物资捐赠记录 | `/api/donation/list` |
| `get_user_profile` | 我的昵称 / 账号 / 余额 | `/api/common/user/getInfo` |
| `get_around_hero` | 身边英雄 | `/api/around/list` |

### 怎么配 Key

不用改代码，AI 页右上角 **「设置」** 里填「接口地址 / 模型名 / API Key」：

| 服务 | 接口地址 | 模型名 |
| :--- | :--- | :--- |
| DeepSeek | `https://api.deepseek.com` | `deepseek-chat` |
| 阿里百炼 / 通义千问 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` |
| 月之暗面 Kimi | `https://api.moonshot.cn/v1` | `moonshot-v1-8k` |
| 智谱 | `https://open.bigmodel.cn/api/paas/v4` | `glm-4-flash` |

也可以写死在 `config/index.js` 的 `AI.apiKey`。**留空就是本地数据模式**，照样能演示。

### 流式只在 H5 是真的

- **H5**：用 `fetch` + `ReadableStream` 真流式，自己解 SSE（空行切事件、半截 JSON 跳过），
  `TextDecoder(..., { stream: true })` 处理「一个汉字 3 字节被切在包边界」的情况；这段被 `// #ifdef H5` 包着，App 端整块不进包。
- **App / APK 端**：没有 `fetch`，走 `uni.request` 一次拿全量（`stream: false`，超时放宽到 60 秒），
  回答是一整段出来的——不是卡了，是这个壳里没有流式通道。

### 性能说实话

- 不需要查数据 → **1 次**请求；
- 需要查数据 → **3 次**（规划调工具 → 整理结果 → 输出），最多 `maxToolRounds: 3` 轮，防止一直查；
- 只带最近 `historyLimit: 12` 条上下文，不然每轮都把整段对话重发一遍（按 token 计费）。

## 📊 数据分析：首屏为什么慢

三个分析接口**只有分页、没有聚合**，要算全年必须拉全量：

| 数据 | 条数 | 做法 |
| :--- | :--- | :--- |
| 评论 | 9,651 条 | `pageSize=5000` 分两页，`fetchAll()` 串行拉完再按 12 个月统计 |
| 阅读记录 | 2,448 条 | 同上，另算图书类型占比 |

所以首屏 3~8 秒，是接口设计决定的，不是卡死。原版也是这个行为。

## 📱 为什么 APK 是一层 WebView 壳

DCloud 的离线打包（HBuilder-Integrate-AS）要两样东西：后台注册过的合法 `appid`，和与它绑定的 `Appkey`。
本项目的 appid 是 `__UNI__DEEP2026`，**格式不合规**（`__UNI__` 后面必须是 7 位十六进制），后台不认，
申请不到 Appkey；另外本机 `dl.dcloud.net.cn` 不通，下不到配套 SDK。

所以走 `android/` 这层壳：起一个全屏 WebView，用虚拟域名 `http://appassets.androidplatform.net`
把打进 APK 的页面提供出来。项目里没有任何 `plus.*` 调用，功能上不缺东西。

> 为什么虚拟域名用 `http` 不用 `https`：后端接口是 `http`，页面若是 `https`，请求会被 WebView 当**混合内容**拦掉。
>
> 所以壳的 `AndroidManifest.xml` 里必须有两样东西：`INTERNET` 权限，和 `android:usesCleartextTraffic="true"`。
> 少了任何一个，Android 9+ 上要么白屏、要么请求还没发出去就报一串
> `网络异常：request system error`——那不是后端的问题，是系统把明文 HTTP 拦了。

APK 里开了 WebView 调试：手机连电脑，Chrome 打开 `chrome://inspect` 就能看到页面、控制台报错和网络请求。

## ✅ 已核对的信息（静态核对，不是运行结果）

| 检查项 | 怎么核的 | 结果 |
| :--- | :--- | :--- |
| 页面数量 / tab | 读 `pages.json` | 13 个页面，5 个 tab，3 个页面开了 `enablePullDownRefresh` |
| 接口函数 | 读 `api/index.js` 默认导出 | 27 个接口函数 + `fetchAll` |
| AI 工具 | 读 `utils/ai.js` 的 `TOOLS` | 11 个 |
| 后端地址 | 读 `config/index.js` | 全项目只有一处 `BASE_URL` + 一处 `IMG_URL` |
| APK 身份 | 读 `android/app/build.gradle` | `com.deep.digitallife` / 1.3.0 / 130 / minSdk 23 / targetSdk 34 |
| Gradle 版本 | 读 `gradle/wrapper/gradle-wrapper.properties` | 8.13（腾讯云镜像） |
| 讲义与截图 | 数 `docs/` | 3 份文档（DOCX×2 + PPTX）+ 33 张 PNG |
| 签名材料 | 读 `.gitignore` | `*.apk` / `*.jks` / `*.keystore` / `signing.properties` 全部排除 |

> 说明：以上是**读代码核对**的结论。仓库里不含编译产物、不含 APK，本鲸鱼也没有在这里重新跑一次
> `build-apk.bat` 和真机安装——打包结果请以你自己那台机器为准。

## ⚠️ 已知限制

1. **这个 APK 不是 DCloud 云打包的原生包**，是「H5 产物 + WebView 壳」，拿不到相机 / 蓝牙 / 推送（本项目也用不到）。
2. **H5 端可能被跨域拦住**：接口没开 `Access-Control-Allow-Origin` 时浏览器会拦；App 端没有跨域问题——**现场演示用 APK，别用浏览器**。
3. **数据分析页首次 3~8 秒**，原因见上一节。
4. **「身边英雄」接口文档没写返回字段**，字段名是按实测猜的，能正常显示。
5. **头像上传只传文件、不保存**：后端没有「保存头像」接口，退出去再进来会恢复原头像（原版同）。
6. **Key 写死在 `config/index.js` 会原样打进 APK**：要外传 APK 或交源码前先清空；界面上填的 Key 存在本机存储里。
7. **`manifest.json` 的版本号是历史遗留**：里面写的是 `1.0.0 / 100`，APK 真正的版本号在 `android/app/build.gradle`（`1.3.0 / 130`），改版本时两处都看一眼。

## 🛠️ 想加东西，从哪下手

| 想改什么 | 改哪里 |
| :--- | :--- |
| 接口地址 / 端口 | `config/index.js` 的 `BASE_URL` |
| 加一个后端接口 | `api/index.js` 加一个函数（一行 `http.get/post` 就够） |
| 让 AI 也能用这个接口 | `utils/ai.js` 里 `TOOLS` 加一条 + `execTool` 加一个 `case` |
| 加一个页面 | `pages/` 下建同名 `.vue` + `pages.json` 的 `pages` 加一条 |
| 改底部 tab | `pages.json` 的 `tabBar.list`（最多 5 个） |
| 改主题色 | `uni.scss` 的 `$dl-primary` + `pages.json` 的 `navigationBarBackgroundColor` / `tabBar.selectedColor` |
| 改全局样式 | `App.vue`（`.dl-*` 开头的类） |
| 改包名 / 版本 / 签名 | `android/app/build.gradle` |

## 🗓️ 版本与配置文件

当前版本：**1.3.0（versionCode 130）**，包名 `com.deep.digitallife`，minSdk 23（Android 6.0+）。

| 文件 | 管什么 |
| :--- | :--- |
| `android/app/build.gradle` | 包名、versionName / versionCode、minSdk / targetSdk、签名配置 |
| `manifest.json` | 应用名、appid、安卓权限、H5 端口（5175，hash 路由） |
| `pages.json` | 页面、tab、导航栏配色、easycom |
| `config/index.js` | 后端地址、图片前缀、超时（15 s）、AI 参数、本地存储键名 |

## 🤝 贡献

欢迎提 Issue / PR。提交前请确认：

- **不要提交** `*.jks` / `*.keystore` / `signing.properties` / `*.apk`，这些已经被 `.gitignore` 挡住，但网页上「Upload files」不受它管；
- 不要在代码里硬编码 API Key（留空就是本地数据模式，演示照样能跑）；
- 改页面请沿用 `.dl-*` 类名体系，公共样式放 `App.vue`；
- 新增依赖请说明用途，这个项目刻意做到「零第三方依赖」（图表也是手画的）。

## 📄 许可证

本项目采用 [MIT License](LICENSE)。

## 📮 联系

- 作者：FAL007-CN
- 后端接口为中慧集团公开实训版本，技术交流 QQ：3997796918（表明来意，周末在线）
- Issue：[github.com/FAL007-CN/uni-app-DEEP-V1.3.0/issues](https://github.com/FAL007-CN/uni-app-DEEP-V1.3.0/issues)

---

<div align="center">

**如果这个项目对你有帮助，点个 ⭐ Star 支持一下吧**

</div>
