# 安装与固定版本

运行时资产固定在本仓库提交 `eed0972cb779c6f1c47df66a0ea7d939e6d8780e`。所有五个模块中的远程脚本和图标均固定到该完整提交 SHA；仓库根目录的脚本与自行构建的 dist 文件相同。完整源码、测试及原始许可证见 [源码压缩包](siri-llm-v1.7.0-source.zip)。使用 npm ci --ignore-scripts、npm test 和 npm run build 可复现产物。配置生成器的图标按 scriptBase 推导；本次发布在根目录托管脚本，模块生成后将 dist/ 和 icons/ 路径映射至根目录。

小火箭使用 [Siri.LLM.shadowrocket.sgmodule](Siri.LLM.shadowrocket.sgmodule)，在 GitHub 文件页面查看对应提交的 Raw 地址，复制带完整 SHA 的网址，不要复制 main 分支地址。其他代理分别使用对应模块。先读 [审查报告](SECURITY-REVIEW.md)，只有确认接受风险后再启用。不要使用明文 HTTP 中转、不要填写真实账号密码；仅配置专用可撤销 API Key。真机未验证。

第三方 Apache-2.0 许可证：[NSNanoCat-util.txt](NSNanoCat-util.txt)。
