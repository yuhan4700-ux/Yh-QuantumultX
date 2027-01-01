# Yh-QuantumultX
Yh自用版 Quantumult X 配置及自动更新规则

## 首次使用

1. 备份手机上的现有配置，在本机保存。将 [Yh.conf](https://raw.githubusercontent.com/yuhan4700-ux/Yh-QuantumultX/main/Yh.conf) 下载为新的本地配置。
2. 自行添加节点或节点订阅，检查 HK、JP、SG、TW、US 分组。若地区为空，在对应应用组中选择 AllNodes 并指定节点。
3. 更新分流资源，确认 Yh-Domains 加载成功。使用规则分流模式。已安装旧版的用户也需切换一次新版，旧版本地规则不会自动迁移。
4. MITM 为可选功能。仅在需要腾讯地图和豆瓣开屏重写时，在设备上配置证书并开启重写和 MITM。解密范围覆盖名单内主机的 HTTPS 请求。

## 维护与回退

[域名规则](rules/domains.list) 保留每条规则的策略，勿设置统一覆盖策略。模板另引用 23 份上游规则，资源同步间隔均为 24 小时。主配置、重写和证书不会随域名规则更新。规则修改合并到 main 后生效。需要回退时，恢复历史提交的规则并手动刷新资源，或切回本机备份。

## 变更记录

2027-01-01 初版将 172 条域名规则从本地模板拆出，保留 30 个策略组、16 条本地分流及 3 条本地重写。请勿提交手机导出的配置、节点凭据、订阅地址或证书私钥。

上游项目包括 [blackmatrix7](https://github.com/blackmatrix7/ios_rule_script) 和 [Qure](https://github.com/Koolson/Qure)。
