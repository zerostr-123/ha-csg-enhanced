# China Southern Power Grid Statistics (Enhanced)

修复南网电费实体 `unknown`，并提供历史每日电费（阶梯电价校准）、独立查询页与
Lovelace 日历卡片。安装后打开 `/csg_stat/csg_daily_cost.html` 即可查询。

- 详细文档见 [README](https://github.com/zerostr-123/ha-csg-enhanced#readme)
- 卡片添加步骤见 README「给使用者：怎么把日历卡片加到仪表盘」
- 基于 linysky 的原集成，GPL-3.0

> v1.6.4：修复 v1.6.3 中 `sensor.py` 的 `UpdateFailed` 导入错误导致集成无法加载的问题。
> v1.6.3：修复「本月日历只剩最近 2 天」（改用整月缓存补全并避免刷新被刷回），
> 并修复登录报错英文乱码、网络抖动误判登录过期导致的「跑一阵会掉 / 重启登录失败」；
> v1.6.0 的 🎨 皮肤切换、v1.5.3 的中文 / 拼音实体 ID 兼容、v1.5.2 的手机自适应与年度累计跟随年份均保留，详见 README 更新记录。
