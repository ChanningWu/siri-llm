# 个人加固分支（personal-hardened）

这是 ChanningWu 自用 fork 的个人分支，只在自己的设备上使用，不对外发布。
上游：SirilLM/siri-llm（作者 baby，MIT）。本分支不跟随上游自动更新。

## 与上游的差别

1. **自托管脚本路径**：五个工具的配置文件里，脚本和图标都指向
   `raw.githubusercontent.com/ChanningWu/siri-llm/personal-hardened/...`，
   不再加载上游 main 分支的最新代码。重新构建时必须带：
   `SCRIPT_BASE=https://raw.githubusercontent.com/ChanningWu/siri-llm/personal-hardened/dist npm run build`
2. **中转/自定义服务商地址强制 https**：`http://` 只允许本机和局域网
   （localhost、*.local、127./10./192.168./172.16–31.、::1），
   公网 http 地址会被拒绝，避免密钥和对话明文过网。
3. **设置面板令牌加固**：优先用 `crypto.getRandomValues`；引擎没有 WebCrypto 时
   退回 `Math.random` 但令牌加长一倍（64 个十六进制字符）。没有做成「无安全随机数
   就拒绝打开面板」——Shadowrocket 上面板是唯一的配置入口，引擎若缺 WebCrypto
   会直接砖掉，得不偿失。令牌本身 2 小时不用即过期、常数时间比较。

## 安装（Shadowrocket）

模块地址：
https://raw.githubusercontent.com/ChanningWu/siri-llm/personal-hardened/Siri.LLM.shadowrocket.sgmodule

需要 Shadowrocket 2.2.78 及以上；先开启 HTTPS 解密（MITM）并信任证书。
更新模块后若不再接管，重新创建一次 HTTPS 解密证书。

## 密钥

API 密钥明文存在 Shadowrocket 本地存储里，这是代理工具的固有限制。
只填单独创建、设了额度上限的密钥，不要用主力密钥。

## 同步上游

上游出新版时先看 diff、跑完整测试（`npm test`），确认无异常再合并到本分支，
重新构建（带上面的 SCRIPT_BASE）后推送。不要直接把上游 main 合进来就用。
