小满 · GPT 动态启动入口 V2.0

功能：打开网页后先播放约 4.8 秒的温柔欢迎动画，然后自动跳转到 https://chatgpt.com/ 。页面也提供“立即进入 GPT”按钮作为备用。

重要说明：这不是对官方 ChatGPT App 内部启动画面的修改，也不能把动画嵌入 ChatGPT 官方应用。跳转后由 iPadOS/浏览器决定打开已安装的 ChatGPT App 还是 ChatGPT 网页版；不同设备和浏览器表现可能不同。若跳到网页，可从网页继续使用，也可手动切换到 ChatGPT App。

部署更新：将本压缩包中的全部文件上传并覆盖 GitHub 仓库根目录原有同名文件，提交更改。GitHub Pages 会自动重新部署。

iPad 安装：用 Safari 打开 GitHub Pages 网址，分享 -> 添加到主屏幕。若之前已添加旧版图标，建议删除旧图标后重新添加，以确保使用新启动页。

文件：index.html（启动动画与跳转）、xiaoman-splash.png（小满形象）、manifest.webmanifest、sw.js、icon.svg。
