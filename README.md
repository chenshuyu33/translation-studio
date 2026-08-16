中英互译工作台 · Translation Studio v3.2 —— 手机版使用说明
============================================================

【推荐：永久网址（电脑关机也能用）】
手机浏览器打开：
    https://chenshuyu33.github.io/translation-studio/
· 首次打开后应用会缓存进手机，之后断网、电脑关机都能正常使用
· Android：Chrome/Edge 右上角菜单 →「安装应用」→ 桌面出现 App 图标
· iPhone/iPad：Safari → 分享 →「添加到主屏幕」
· 页面底部有「📥 下载离线单文件版」按钮，下载本 zip 后解压即用

【这个包里有什么】
1. TranslationStudio.html   单文件完整应用（考点词库已内嵌，离线可用）
2. wordbank_data.js         考点词库数据原文件（备份/替换用）
3. wordbank_update.json     在线更新包（可选，传到 GitHub/Gitee 后可在
                            应用「联网更新」里填写地址）
4. manifest.webmanifest / sw.js / icon-*.png
                            PWA 安装支持文件（重新托管时用）

【zip 版怎么用（不依赖电脑）】
解压后直接点 TranslationStudio.html：
· Android：用 Chrome / Edge / 夸克 打开；建议「添加到主屏幕」
· iPhone/iPad：Safari 不能直接运行本地 HTML，用 Documents / QQ浏览器
  打开，或直接用上面的永久网址

【功能说明】
· ①互译工作台：规则引擎完全离线可用；「LLM 模式」需在设置里填 API Key
· ②考点词汇库 / ③词语衍生 / ④真题例句 / ⑥佳句工作台：全部离线可用
· 🧩 作文生成器（考试模式）：贴中文作文提示（题目+提纲）→ 一键生成英文作文，
  四级/高考/专升本三档字数与结构；无 Key 规则引擎成文，配置 Key 自动升级 LLM
· 🔝 佳句优化 v1/v2：v1 地道自然，v2 自动升级为高级句型（非谓语/倒装/强调句/
  名词化/被动/虚拟语气），可一键加入句库；配 Key 可「✨ LLM 高级句型」再改写
· 自己添加的词条、设置等都保存在手机浏览器本地，不清缓存就不会丢
· 想备份自己整理的词：用页面里的「📤 导出」

版本：v3.2（PWA：可安装到桌面、断网可用；v3.2 新增考试模式作文生成器）
