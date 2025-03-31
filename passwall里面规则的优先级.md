 集合优先顺序总结
基于上述规则，从高到低排列集合的优先级如下：

入站流量（PSW_MANGLE）
passwall_lan: 最高优先级，直连。
passwall_vps: 次高优先级，直连。
passwall_local: 通过 iif "lo" 规则处理本地流量，优先级低于 LAN 和 VPS。
passwall_white: 直连列表，优先级较高。
passwall_block: 屏蔽列表，匹配后丢弃。
passwall_black、passwall_gfw、passwall_chn、passwall_shunt:
UDP 443：black 和 gfw 丢弃，chn 直连，shunt 丢弃。
TCP 指定端口：black、gfw、shunt 代理，chn 直连。
其他 UDP：black、gfw、shunt 代理，chn 直连。
优先级顺序：black ≈ gfw > chn > shunt（因规则顺序和动作差异）。
出站流量（PSW_OUTPUT_MANGLE）
passwall_lan: 最高优先级，直连。
passwall_vps: 次高优先级，直连。
passwall_white: 直连列表，优先级较高。
passwall_block: 屏蔽列表，匹配后丢弃。
passwall_black、passwall_gfw、passwall_chn、passwall_shunt:
UDP 443：black 和 gfw 丢弃，chn 直连，shunt 丢弃。
TCP 指定端口：black、gfw、shunt 代理，chn 直连。
其他 UDP：black、gfw、shunt 代理，chn 直连。
优先级顺序：black ≈ gfw > chn > shunt。
综合优先级
passwall_lan: 始终最高，直连。
passwall_vps: 次高，直连。
passwall_white: 直连，高于屏蔽和代理规则。
passwall_block: 屏蔽，高于代理规则。
passwall_local: 本地流量，优先级因链不同而变化（dstnat 中用于 DNS）。
passwall_black ≈ passwall_gfw: 代理或丢弃（视协议和端口），优先级相近。
passwall_chn: 通常直连，优先级低于 black 和 gfw。
passwall_shunt: 分流，优先级最低（常后于其他集合处理）。
5. 结论
优先顺序: passwall_lan > passwall_vps > passwall_white > passwall_block > passwall_local > passwall_black ≈ passwall_gfw > passwall_chn > passwall_shunt。
解释:
lan 和 vps 最先匹配，确保本地网络和 VPS 流量不被代理。
white 和 block 优先于代理规则，分别直连和屏蔽。
local 主要用于 DNS 或本地流量，优先级因场景而异。
black 和 gfw 用于强制代理，优先级高于 chn（直连）和 shunt（分流）。
当前配置特点: 由于 white、black、block、shunt 为空，实际优先级主要体现在 lan、vps、gfw 和 chn 上。
