# v1.7.0 静态安全审查（2026-12-18）

上游提交：23b18610cf9debde62db45addc9675fd23b4b366。MIT（baby / Yu9191），@nsnanocat/util 2.7.5（Apache-2.0）。通过 GitHub 取得源码、锁文件、图标，使用 Node 24 和 npm ci --ignore-scripts 构建，五份产物的 Git Blob SHA 与上游一致。652 测试通过、4 跳过、0 失败。修改仅涉及配置生成器的仓库地址和图标地址，测试再次通过。

## 发现及风险
- src/settings.mjs、src/deps.mjs：API Key 保存在代理工具持久化存储中，未见项目级加密；不是 iOS Keychain。其他具备该存储访问能力的脚本可能有风险。
- src/web-api.mjs：常规 Key 字段只返回遮蔽提示，但自定义 Headers/Body、URL 可能含秘密，会进入面板视图。勿在这些字段放个人令牌。
- src/account.mjs：读取原始千问 JWT 的 sub 作为账号标识，查看的此路径未发现将原始 JWT 发送给模型；src/forward.mjs 在 Quantumult X 放行模式向原始服务重发原请求。
- src/web-auth.mjs：面板 token 首选 crypto.getRandomValues，但不支持时回退 Math.random；两小时滑动有效期，URL 内传递，有浏览器历史风险。CSP、no-store、no-referrer、同源请求头检查降低风险但不能彻底消除。
- src/urls.mjs、src/settings-rules.mjs：中转允许 HTTP；禁止在实际使用中选择明文地址，避免 API Key、对话、照片泄露。只用可信 HTTPS 服务。
- src/llm.mjs、src/image.mjs：文字、写作及识图内容按用户配置发送至模型服务商；生成图可从服务端返回的 URL 下载，未证明每个下载目标均可信。非本地模型并非本地处理。
- src/session.mjs、src/state.mjs：本地缓存最多六个会话、每会话 24 条，一小时内可恢复，另存生成图片与运行统计；过期不代表立即物理擦除。
- src/deps.mjs 避免引入会打印原始参数的 util 包入口；日志仍可能暴露上游错误信息。建议关闭调试日志。
- src 下未观察到 eval/new Function 或动态 import 调用；配置原本包含可变 main URL。固定 SHA 避免上游静默改脚本，但不能防止仓库删除、服务商不当处理或其他代理脚本访问。
- MITM 仍解密三个指定域名的流量；须检查其他配置与模块，避免全局解密。

## 局限
静态审查、部分依赖路径检查与自动化测试，不是专业渗透测试、安全认证或完整供应链审计；未用用户的 API Key、Token 或真实 Siri 请求，没有进行 iPhone 真机验证。风险点未全部修复；不要把本版本视作已全面加固。仅使用专门、低额度、可撤销的 API Key。保留原作者许可证及署名。
