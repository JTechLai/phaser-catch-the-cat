# 捉住小猫

[开始游戏](https://ganlvtech.github.io/phaser-catch-the-cat/)
[![Build Status](https://www.travis-ci.org/ganlvtech/phaser-catch-the-cat.svg?branch=master)](https://www.travis-ci.org/ganlvtech/phaser-catch-the-cat)

## 游戏玩法

* 点击小圆点，围住小猫。
* 你点击一次，小猫走一次。
* 直到你把小猫围住（赢），或者小猫走到边界并逃跑（输）。

## 部署

首先引入游戏框架 `phaser.min.js`

```html
<script src="phaser.min.js"></script>
```

然后引入游戏代码 `catch-the-cat.js`

```html
<script src="catch-the-cat.js"></script>
```

然后在指定的 div 中新建一个游戏的 canvas，并开始游戏

```html
<div id="catch-the-cat"></div>
<script>
    window.game = new CatchTheCatGame({
        w: 11,
        h: 11,
        r: 20,
        initialWallCount: 8,
        backgroundColor: 0xeeeeee,
        parent: 'catch-the-cat',
        statusBarAlign: 'center',
        credit: 'github.com/ganlvtech'
    });
</script>
```

参数列表：

| 参数  | 值    | 说明       |
| :---: | :---: | :--------- |
| w     | `11`  | 横向格子数 |
| h     | `11`  | 竖向格子数 |
| r     | `20`  | 圆半径像素 |

非必选参数：

| 参数            | 值                     | 说明                                |
| :-------------: | :--------------------- | :---------------------------------- |
| backgroundColor | `0xeeeeee`             | 背景颜色                            |
| parent          | `catch-the-cat`        | 父元素的 id 或 DOM 对象             |
| statusBarAlign  | `center`               | 状态栏左对齐 `left` 或居中 `center` |
| credit          | `github.com/ganlvtech` | 右下角的备注信息                    |

## 自己编写算法

参考 `src/solvers/` 中提供的例子编写算法，并使用下列代码替换。

```js
window.game.solver = yourSolver;
```

这个 solver 的返回值即为猫要往哪个方向走一步，如果撞墙则算玩家获胜

| 值 | 说明 |
| :--- | :---------------------- |
| -1 | 猫主动弃权 |
| 0  | 左 |
| 1  | 左上 |
| 2  | 右上 |
| 3  | 右 |
| 4  | 右下 |
| 5  | 左下 |

猫站在星号的位置，数字代表每个方向的编号

```plain
 1 2
0 * 3
 5 4
```

例如

```js
window.game.solver = function (blocksIsWall, i, j) {
    return 0;
};
```

即：一直向左走，直到撞墙。

## 说明

* 游戏的思路和小猫的图片来源于 [www.gamedesign.jp](https://www.gamedesign.jp/flash/chatnoir/chatnoir.html)，原来的游戏名叫 Chat Noir，我只是尝试用 javascript 重写一遍。

## Lobster MVP Phase1 改造计划（微信小游戏 + 广告 + 换皮）

### 目标
- 在 **7天内** 基于现有玩法交付可提审版本：`捉猫` → `捉龙虾`。
- 保持「轻操作 + 短局时长」特性，强化复玩与广告转化。

### 一、微信小游戏改造
1. **Phaser 运行环境适配（P0）**
   - 引入微信小游戏适配方案（Canvas、输入、音频、资源路径）。
   - 校验 Phaser 在微信端渲染与触摸事件一致性。
2. **构建链路（P0）**
   - 在现有 webpack 基础上增加小游戏构建目标（产物可直接导入微信开发者工具）。
   - 静态资源规范化（图片/音频目录、压缩与缓存策略）。
3. **平台能力（P1）**
   - 接入分享、基础埋点（关卡开始/结束、失败、广告完成）。
   - 失败与重开流程适配微信交互习惯。

### 二、广告位设计（P0）
- **激励视频广告**：
  - 失败后看广告获得一次「撤销一步」或「重掷初始障碍」机会（每局 1 次）。
- **Banner 广告**：
  - 首页/结算页底部展示，局内关键决策区隐藏避免误触。
- **插屏广告（可选）**：
  - 每 3 局触发一次，严格频控并支持冷却。

### 三、换皮方向（P1）
- 主题名：`Catch the Lobster`（海滩/海底主题）
- 改造项：
  - 角色：小猫替换为龙虾角色（待机/移动/被困反馈）。
  - 棋盘：圆点换为海泡/礁石风格；围堵成功增加庆祝特效。
  - UI：按钮、状态栏、结算文案统一龙虾主题。

### 四、1周 MVP 排期
- D1: Phaser 微信适配验证 + 构建脚本
- D2: 玩法主循环在微信端跑通
- D3: 激励/Banner 广告接入与兜底
- D4: 龙虾换皮资源接入
- D5: 埋点与关卡参数调优
- D6: 真机测试与性能修正
- D7: 提审包输出

### 五、今日内执行清单
- [ ] 跑通微信开发者工具最小可玩版本
- [ ] 接入激励视频占位与回调链路
- [ ] 完成 Banner 占位与场景显示策略
- [ ] 提交第一版换皮素材占位（角色+棋盘）
- [ ] 输出可提审差距清单（技术/素材/合规）

## License

MIT License