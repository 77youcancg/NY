# 超兽武装 · 绿地对战

这是可直接发布的静态网站，已包含双角色、龙战闪驰、战斗音频和场景。无需安装依赖或编译。

## 在 GitHub Pages 发布

1. 解压下载的 ZIP，在 GitHub 新建一个空仓库，例如 guardian-game。使用免费个人账号时可选 Public 公开仓库。公开前请确认角色和音频等素材的发布授权。
2. 在仓库选择 uploading an existing file 或 Add file → Upload files。选中解压后的全部文件一起上传，点击 Commit changes。确认在仓库首页直接看得到 index.html，文件名大小写保持原样。
3. 打开 Settings → Pages，在 Build and deployment 下选 Deploy from a branch，再选 main 和 / (root)，点击 Save。
4. 等待部署成功，点击 Visit site。链接通常为 https://用户名.github.io/仓库名/ 。更新版本后可按 Ctrl + Shift + R 强制刷新。

## 操作

用支持 WebGL 2 的桌面浏览器打开网站。首次加载需要下载模型，请等待角色出现。直接双击本地 HTML 可能被浏览器拦截。若需本地测试，在本目录运行 python -m http.server 8000 后访问 http://localhost:8000/ 。

- P 开始或结束对战，T 切换角色，M 切换场景。
- WASD 移动，Shift 奔跑，空格跳跃或二段跳，C 下蹲。
- J 拳击或挥剑，L 踢击，K 疾冲，Q 大招。
- 蓝甲可用 H 召剑，B 召车，F 上下车。

请保持所有文件在同一目录。duo.js 是打包后的游戏程序，包含场景、技能和部分声音。独立的 GLB、MP3 和 WAV 文件也需要上传。
