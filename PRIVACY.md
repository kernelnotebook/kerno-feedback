# Kerno Privacy Policy

_Last updated: 2026-12-10_

Kerno is a Chrome extension that turns LeetCode problems, web pages and your own notes into spaced-review cards and saves them to a **private GitHub repository that you own and choose**.

**Kerno has no server.** The developer does not receive, store, or have access to any of your data. Everything Kerno handles stays in your browser or goes directly from your browser to LeetCode or GitHub.

## What Kerno handles and where it goes

| Data | Where it comes from | Where it goes |
|---|---|---|
| Your LeetCode submissions (problem, status, language, time; your submitted code is not stored) | leetcode.com, using your existing logged-in session | Your browser's local storage, then your own GitHub repo |
| Your notes and review history | You type them in the side panel | Your browser's local storage, then your own GitHub repo |
| The URL and title of the current tab | The active tab, only while the side panel is open | Used to show the matching card; saved only if you make a card from that page |
| GitHub access token | GitHub's device sign-in flow, after you approve it | Your browser's local storage only. Sent only to github.com / api.github.com |
| List of your repositories where the Kerno GitHub App is installed | api.github.com | Shown so you can pick one; the choice is stored locally |

Kerno does **not**:
- send any data to the developer or to any third party other than LeetCode and GitHub (if your own note embeds an image by its web address, showing that note loads the image from that site, as any web page would);
- use analytics, tracking, ads, or crowd data;
- sell or transfer user data, or use it for anything unrelated to Kerno's single purpose;
- read the content of web pages other than LeetCode problem/submission pages (on those, it only checks whether a submission result has appeared).

## Feedback

The "Feedback…" option opens a pre-filled new-issue page on the public GitHub repository `kernelnotebook/kerno-feedback`. Nothing is sent until you press Submit on GitHub yourself. The pre-filled text contains only what you wrote, the Kerno version and the browser version.

## Your control

- **Disconnect:** revoke Kerno in GitHub → Settings → Applications. Kerno then deletes its stored token.
- **Delete local data:** remove the extension; Chrome deletes all its local storage.
- **Delete synced data:** it is in your own GitHub repository; delete or edit it there.

## Contact

Open an issue at https://github.com/kernelnotebook/kerno-feedback/issues.

---

# Kerno 隐私政策

_更新于 2026-12-10_

Kerno 是一个 Chrome 扩展，把 LeetCode 题、网页和你自己的笔记做成按时间复习的卡片，存进**你自己选的、属于你的私有 GitHub 仓库**。

**Kerno 没有服务器。** 开发者收不到、存不了、也看不到你的任何数据。数据只在你的浏览器里，或由浏览器直接发给 LeetCode / GitHub。

- **LeetCode 提交记录**（题目、结果、语言、时间；不保存你提交的代码）：用你已登录的 LeetCode 会话从 leetcode.com 读取，存在浏览器本地，再写进你自己的 GitHub 仓库。
- **笔记和复习记录**：你在侧栏里写的，存在本地，再写进你的仓库。
- **当前标签页的网址和标题**：只有侧栏开着时才读，用来显示对应的卡片；只有你用这个页面建卡时才会保存。
- **GitHub 授权 token**：你在 GitHub 上批准后得到，只存在浏览器本地，只发给 github.com / api.github.com。
- **装了 Kerno GitHub App 的仓库列表**：给你选仓库用，选择结果存在本地。

Kerno **不会**：把数据发给开发者或 LeetCode、GitHub 以外的任何第三方；做统计、追踪、广告；出售或转让数据；读取 LeetCode 题目页 / 提交页以外网页的内容（在这两种页面上也只看提交结果是否出现）。

如果你的笔记里放了外链图片，显示这条笔记时会从那个网站加载图片，和普通网页一样。

**反馈**：「反馈…」只是打开公开仓库 `kernelnotebook/kerno-feedback` 预填好的新建 issue 页，你自己在 GitHub 上点提交才会发出去，内容只有你写的话、Kerno 版本和浏览器版本。

**你能做的**：在 GitHub → Settings → Applications 撤销授权即断开，Kerno 会删掉本地 token；卸载扩展即删除全部本地数据；同步出去的数据在你自己的仓库里，自己删改。

**联系**：https://github.com/kernelnotebook/kerno-feedback/issues
