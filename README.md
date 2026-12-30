# FeiPlay TV

FeiPlay 是 [Koreplay](https://github.com/ingriddaleusag-dotcom/Koreplay)
的 Android TV 二次开发版：保留 Kore 核心（core / player / pyramid /
quickjs），界面全部用 Android 原生 View / RecyclerView 重写，
不用 Compose、不用毛玻璃 / 阴影、不开 R8、不预置任何接口。

- 包名 `com.feiplay.tv.native`，可见名 FeiPlay
- 64 位（arm64-v8a）与 32 位（armeabi-v7a）分开出包，不混包
- Android 8.0（API 26）及以上，当前版本 1.6.6
- 1280×720 设计稿等比缩放，大小电视同布局

## 下载

全部版本见 [Releases](https://github.com/wentuo121/FeiPlay-TV/releases)，
在库里选对应包下载：不带 `-32` 的是 64 位，带 `-32` 的是 32 位。
装错位数可能装不上或打不开，按盒子位数选。

## 功能

- 首页、直播、短剧、搜索、收藏、历史、推荐
- 详情页：小窗播放、线路 / 选集、合集、简介、剧评
- TMDB 详情（样式一 / 样式二），需自填 Token
- 直播：分组频道、节目单、回看、备线自动切换
- 弹幕（含 WebSocket 实时弹幕）、音轨、字幕、倍速
- 设置 14 项：接口、直播、播放、弹幕外观、主题、备份、更新日志等
- 弹幕行数可调 2 / 3 / 4 / 5 行

## 使用

FeiPlay 不内置任何媒体源。安装后在「设置 → 接口配置」填写
你自己的接口地址，直播在「设置 → 直播配置」添加订阅。

## 已知限制

- Node 类接口（`index.js.md5`，猫源）不支持，填了会提示换普通接口
- 没有下载功能，播放内核只有 EXO（Media3），没有 IJK
- Trakt 双向同步未接通

## 匿名统计

默认开，可在「设置 → 关于 → 匿名统计」关掉。每天最多报一次，
只报版本号、32/64 位、设备型号和本地随机编号，
不报看什么、账号和接口地址。

## 源码与构建

FeiPlay TV 源码在
[`feiplay-tv`](https://github.com/wentuo121/FeiPlay-TV/tree/feiplay-tv)
分支。构建需要 JDK 21、Android SDK 与 Python 3.10；
签名钥匙与密码不入库，由环境变量传入：

```bash
export FEIPLAY_KEYSTORE=/path/to/your.keystore
export FEIPLAY_STORE_PASSWORD=...
export FEIPLAY_KEY_PASSWORD=...
./build-native.sh
# 32 位包单独打：
./build-native.sh -PfeiplayAbi=armeabi-v7a
```

不传签名时打的是未签名调试包，不能覆盖官方包。

## 协议与二次开发

Copyright (C) 2026 wentuo121

本项目采用 GNU Affero General Public License v3.0（AGPL-3.0）开源，
全文见 [LICENSE](LICENSE)，版权与第三方来源见 [NOTICE](NOTICE)。
原项目仓库：https://github.com/wentuo121/FeiPlay-TV
上游项目：[Koreplay](https://github.com/ingriddaleusag-dotcom/Koreplay)。

改包、二次开发或二次分发（包括只发 APK、不发源码的打包分发）时，
按 AGPL-3.0 必须做到：

1. 保留原作者署名（wentuo121）、上游 Koreplay 署名，以及
   LICENSE、NOTICE 里的全部版权与来源声明，不得抹去或改成自己的。
2. 在分发页面、仓库说明和应用「关于」页挂出原项目仓库链接：
   https://github.com/wentuo121/FeiPlay-TV
3. 公开你改动后的完整对应源码（改了什么要标注修改和日期），
   并以 AGPL-3.0 相同协议授权；通过网络提供修改版服务时，
   同样要向用户提供对应源码。不得闭源分发。
4. 不得冒充官方版：改版不是 wentuo121 发布的，就要写清是二次
   开发版。换了名字、图标或包名分发，上面 1–3 条照样要做到。

只在自己设备上自用、不对外分发的，不受上面分发义务约束。
