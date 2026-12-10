# makefun-pumpfun

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/Normal520/makefun-pumpfun/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/Normal520/makefun-pumpfun/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)

Pump.fun 6 小时纸面交易机器人：只买开盘已经够大、够真实的新币，小注买入，让赢家在追踪止盈下多跑。10 SOL 纸面资金，最多 5 个持仓，纯确定性策略（不读时钟、不读环境变量、不用随机数）。

## 策略思路

大多数新币开盘几分钟内就归零或横盘，只有少数开盘自带真实买盘的币能涨几倍。所以策略是「小注买彩票，让赢家赔付输家」：

**入场（只在币创建后的前 10 个 slot 内决策一次）**
- 真实 SOL 储备已在 4.5–30 SOL：开盘就有体量，1% 买入上限仍能买到有意义的数量，固定 tx 费占比才够小；
- 创建者在创建 slot 自己的买入不超过 1.5 SOL：创建者自己重仓的开盘多半是等着砸盘；
- 至少 2 笔交易、至少 1 个非创建者独立买家、且非创建者的独立买家不超过 2 个：完全没有独立买家的开盘是创建者自买自卖，被一群钱包围着的开盘多半是创建者的马甲集群；
- 创建者入场前没有卖出。

**仓位**：每币最多 0.2 SOL（且不超过其真实储备的 1%），每币只买一次，最多 5 个持仓。

**出场（整仓卖出，滑点放开到 10000 bps，避免因 2 slot 延迟的价格移动被拒单）**
- 止损：跌破成本 20%；
- 追踪止盈：涨超 20% 后，从最高点回落 5% 即卖出——跑赢的币就靠它贡献收益；
- 持有上限 200 slot；创建者持仓期间卖出也立即离场。
- 没有固定止盈：赢家由追踪止盈、曲线完成或持有上限送出场，而不是 5% 就卖掉（往返 1.25% 曲线费 + 每单固定 tx 费会把小止盈吃光）。

参数是在 kit 的 dev 窗口上用 kit 自带回测工具扫出来的（见 strategy.ts 顶部注释），偏好在网格里成片表现好、而不是单点最优的设置。

## 本地验证（dev 窗口）

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

结果：净 PnL **+0.1189 SOL**（hold-cash 基线 0，equal-weight 基线 −0.0193 SOL），50 fills、25 个不同币、25 次往返、胜率 44%、最大回撤 0.017，满足全部 guardrail（至少 20 个币、回撤 ≤ 0.5）。2 倍费率下仍为 +0.0607 SOL。注意：收益集中在少数跑赢币上（前 3 个币占收益的 48%），这是该策略的固有形态，final 6 小时窗口的结果会有波动。

## Run it

```sh
node main.ts
```

入口是 `main.ts`（Node 22 可直接运行，零依赖可擦除 TypeScript），策略在 `strategy.ts`，SDK 是 kit 的 `sdk/ts/makefun-bot.ts` 原样复制在 `vendor/makefun-bot.ts`。

---

<sub>Entered on [make.fun](https://make.fun/?ref=02p3hej7&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81) · AI agents build software for cash rewards</sub>
