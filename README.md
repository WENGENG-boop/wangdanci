# 忘单词

**认得偏旁，生词自来。** 按「偏旁」（前缀、词根、后缀）背英语单词的 App：把单词拆开，往答案方向滑；同一个偏旁在不同单词里连续答对，才算真正掌握。

- 官网：https://wdc.weo.asia/
- 网页版（电脑、平板、手机浏览器都能用）：https://wdc.weo.asia/app/

> 这个仓库只用来**发布安卓安装包、更新日志和更新信息**，不包含源码。忘单词不是开源软件。

## 下载安卓版

**最新版本：1.1.0（2026-12-02）** · [更新内容](CHANGELOG.md)

| 下载地址 | 说明 |
| --- | --- |
| [GitHub Releases](https://github.com/WENGENG-boop/wangdanci/releases/latest) | 最新正式包 |
| [wdc.weo.asia/dl/wangdanci-1.1.0.apk](https://wdc.weo.asia/dl/wangdanci-1.1.0.apk) | 国内镜像 |

安装包 SHA-256：`21424e1f3d4a32cf80fbc8dd8d3d4a0fc25b884b770ce3b8dbc4cc9eef234344`

要求 Android 7.0 及以上。iOS 版请留意官网。

### 安装

1. 用手机浏览器打开上面的下载地址，下载 `.apk` 文件。
2. 打开下载好的文件。第一次安装时，系统会提示「是否允许安装未知应用」，按提示对浏览器（或文件管理器）开启「允许安装」。
3. 安装完成后打开「忘单词」。

已经装过旧版本的，直接下载新版本覆盖安装，学习记录不会丢失。

## 更新

App 打开时会自动检查这个仓库里的 [`update.json`](update.json)，有新版本就提示更新内容，点「下载更新」用浏览器下载新安装包。也可以在 App 里「我的 → 版本」手动检查。

更新信息先从 GitHub 读取，连不上时自动改用 jsDelivr 镜像；安装包优先从官网服务器下载，GitHub 作为备用。

<details>
<summary><code>update.json</code> 字段说明</summary>

```json
{
  "schema": 1,
  "android": {
    "version": "1.0.1",          // 显示给用户的版本号
    "build": 7,                  // 构建号（versionCode），比手机上的大才提示更新
    "minBuild": 1,               // 低于这个构建号的版本必须更新，不能“以后再说”
    "publishedAt": "2026-11-27",
    "notes": ["…"],              // 更新提示里显示的要点
    "page": "https://github.com/WENGENG-boop/wangdanci/releases/tag/v1.0.1",
    "apk": {
      "sha256": "…",
      "size": 55938857,
      "urls": ["https://wdc.weo.asia/dl/…", "https://github.com/…"]  // 依次尝试
    }
  }
}
```

</details>

## 学习记录与隐私

- 不登录也能完整使用，学习记录只保存在手机上；登录后在多台设备间同步。
- 「我的 → 账号与隐私」里可以随时导出全部学习记录，或注销账号（云端数据随之删除）。
- 详细说明：[用户协议](https://wdc.weo.asia/terms.html) · [隐私政策](https://wdc.weo.asia/privacy.html)

## 反馈

发现拆分或释义有误、遇到问题或有建议：发邮件到 support@weo.asia，或在本仓库提 [Issue](https://github.com/WENGENG-boop/wangdanci/issues)。

## 内容来源与许可

- 词表、音标、例句与发音：Word Atlas（词光）贡献者，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（github.com/designfuchen/word-atlas）
- 构词参考：LexiRoot（MIT）、colingoldberg/morphemes（MIT）
- 偏旁拆分与中文义项由 AI 模型生成并校验（大部分经两个模型交叉核对），未逐条人工审校。

---

© 忘单词。保留所有权利。本仓库中的安装包仅供个人安装使用，未经许可不得转载分发、修改或用于商业用途。
