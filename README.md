# 奇门案例网页版

单页静态网页：输入起局时间自动排盘（拆补法、转盘奇门、中宫寄坤、暗干从值使门起），
点击宫位看象义注释与格局，导出客户版 / 自用详细版图片下载到手机。
不保存客户数据到服务器，图片在本机浏览器生成。

入口有简单口令门（前端哈希校验，只是挡普通人，不是真安全；懂行的人能绕过）。

## 部署到 GitHub Pages

1. 在 GitHub 新建公开仓库（例如 `qimen-web`）。
2. 把本目录的 `index.html`、`manifest.json`、`icon.png` 上传到仓库根目录
   （网页上 Add file → Upload files 拖进去即可，或用 GitHub Desktop 提交推送）。
3. 仓库页面 Settings → Pages → Build and deployment：
   Source 选 `Deploy from a branch`，Branch 选 `main` / `(root)`，保存。
4. 等一两分钟，网址就是 `https://<你的GitHub用户名>.github.io/qimen-web/`。
5. 把网址发给客户；客户用 Safari 打开后点分享按钮 →「添加到主屏幕」，
   桌面就有图标，像 App 一样打开，不用装应用、没有证书过期问题。

## 改口令

口令以 SHA-256 哈希写在 `index.html` 的 `PASS_HASH` 里。
换口令时，先算新口令的哈希再替换那一串：

- Mac 终端：`printf '新口令' | sha256sum`（或 `shasum -a 256`）

## 说明

- 默认北京时间，可选真太阳时（填经度，含均时差修正）。
- 节气时刻由太阳黄经推算，误差数分钟，临近交节请核对。
- 纯前端运行，无后台、无数据库、无费用。
