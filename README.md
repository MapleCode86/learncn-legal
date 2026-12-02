# Steady Hand Dev — Site Pages

公开主页与法务页（GitHub Pages 托管）。

## 页面

| 文件 | URL | 用途 |
|---|---|---|
| `index.html` | https://maplecode86.github.io/learncn-legal/ | **主页 / 作品集**。上半：Real Chinese（轮播截图 + 视频 + 获取链接）；下半：其它作品（YouTube 视频 + Upwork） |
| `download/index.html` | https://maplecode86.github.io/learncn-legal/download/ | App 下载落地页，UTM → Google Play referrer |
| `privacy-policy.html` | …/privacy-policy.html | Privacy Policy（English only） |
| `terms-of-use.html` | …/terms-of-use.html | Terms of Use（English only） |
| `support.html` | …/support.html | Support / 反馈入口 |
| `assets/shots/` | — | 从演示视频抽取的 5 张真实应用截图，供主页轮播 |

## 主页维护

- 换截图：替换 `assets/shots/01-*.jpg` ~ `05-*.jpg`（保持文件名即可，无需改 HTML）
- 加作品：在 `index.html` 的 `#works` 区块复制一个 `<a class="work">` 卡片，改标题/链接/缩略图 ID
- 播放量数字写在卡片里，更新时顺手改
- App 状态：`index.html` 的 `.status` 那一行的文字

## 发布到 GitHub Pages（一次性，已完成）

仓库 Settings → Pages → Source 选 `main` 分支 `/ (root)`。推送后几分钟生效。

## 应用内链接常量（Assets/Scripts/AppConstants/AppConstants.cs）

```
public const string PrivacyPolicyURL = "https://maplecode86.github.io/learncn-legal/privacy-policy.html";
public const string TermsOfUseURL    = "https://maplecode86.github.io/learncn-legal/terms-of-use.html";
```

> 若仓库改名，记得同步更新上面两个 URL。
