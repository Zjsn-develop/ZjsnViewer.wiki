登陆服务器：login.jr.moefantasy.com

| 描述   |      API      |
|----------|:-------------:|
| 获取cookie | /index/passportLogin/USERNAME/PASSWORD |

------
游戏服务器：

服务器名|   url 
----------|:-------------
[战舰少女R] CBT          |   zj.alpha.jr.moefantasy.com
[战舰少女R] 胡德         |   s2.jr.moefantasy.com
[战舰少女R] 萨拉托加     |   s3.jr.moefantasy.com
[战舰少女R] 俾斯麦       |   s4.jr.moefantasy.com
[战舰少女R] 声望         |   s5.jr.moefantasy.com
[战舰少女R] 纳尔逊       |   s6.jr.moefantasy.com
[战舰少女R] 空想         |   s7.jr.moefantasy.com
[战舰少女R] 海伦娜       |   s8.jr.moefantasy.com
[战舰少女R] 突击者       |   s9.jr.moefantasy.com
[战舰少女R] 黎赛留       |   s10.jr.moefantasy.com
[战舰少女R] 贝尔法斯特   |   s11.jr.moefantasy.com
[战舰少女R] 埃塞克斯     |   s12.jr.moefantasy.com
[战舰少女R] 列克星敦     |   s101.jr.moefantasy.com
[战舰少女R] 欧根亲王     |   s102.jr.moefantasy.com
[战舰少女R] 提尔比茨     |   s103.jr.moefantasy.com
[战舰少女R] 大青花鱼     |   s104.jr.moefantasy.com
[战舰少女R] 阿拉斯加     |   s105.jr.moefantasy.com
[战舰少女R] 皇家方舟     |   s106.jr.moefantasy.com

------
游戏服务器对应API：

| 描述   |      API      |
|----------|:-------------:|
| 用户登录 | /index/login/UID |
| 获得初始化信息 | /api/initGame/ |
| 获取用户信息 | /active/getUserData |
| 获取奖励 | /task/getAward/AwardID |
| [获取战斗奖励](https://github.com/Zjsn-develop/ZjsnViewer/wiki/pve-getWarResult) | /pve/getWarResult/舰队ID/ |
| 远征 | /explore/start/舰队ID/远征区域ID/ |
| 开发装备 | /dock/buildEquipment/开发槽位/油/弹/钢/铝/ |
| 大型建造~(槽位可以是负数, 无限槽位可能性) | /dock/buildBoat/建造槽位/油/弹/钢/铝/ |
| 获取当前大建Log | /dock/getBuildBoatLog |
| 获取当前开发Log | /dock/getBuildEquipmentLog |
| 获取开发的装备 |  dock/getEquipment/开发槽位/ |
| 获取开发的舰娘 |  dock/getEquipment/建造槽位/ |
| 修复单独舰娘 | /boat/repair/舰娘UID/修理槽位/ |

------
战斗流程

| 描述   |      API      |
|----------|:-------------:|
| 舰队补给 | /boat/supplyBoats/[舰队ID]/ |
| 选择地图 | /pve/cha11enge/地图编号/舰队ID/0[暂时意义不明]/ |
| 下一路径点 (服务器会返回下一路径点ID)| /pve/next/ |
| 侦察 | /pve/spy/ |
| 开战 | /pve/deal/路径点ID/舰队ID/阵型?/ |
| 夜战 | API 暂时缺失 |
| 获得战斗结果 | /pve/getWarResult/0/ |
| goto | 下一路径点(loop) |
