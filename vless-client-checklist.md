# VLESS 协议客户端兼容核对清单（从旧版 SS 迁移必看）

2026 年 9 月起，白月光默认订阅已全面切换为 **VLESS** 协议并逐步下线传统 SS 协议。如果导入订阅后出现“解析失败 / 节点列表为空 / 全部超时”，请先对照下表升级客户端：

| 系统平台         | 可正常支持 VLESS 的维护版客户端           | 不再推荐的老旧客户端（易报错） |
| :--------------- | :---------------------------------------- | :----------------------------- |
| **Windows**      | Clash Verge Rev、FlClash、v2rayN          | 旧版 Clash for Windows         |
| **macOS**        | Clash Verge Rev、FlClash、Stash           | 老版 ClashX                    |
| **Android**      | FlClash、Clash Meta for Android、v2rayNG  | 旧版 Clash for Android         |
| **iOS / iPadOS** | Shadowrocket（小火箭最新版）、Stash、Loon | 多年未更新的旧版代理工具       |

## 切换后 3 步快速自检

1. 删除客户端内旧的 SS 订阅配置，重新从后台复制最新订阅地址导入；
2. 核对本地系统时间误差不超过 60 秒；
3. 若短期内实在无法更换旧客户端，可登录后台进入「订阅管理」查看是否仍有兼容协议切换项，恢复连接后尽快升级软件。

