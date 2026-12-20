# 马里奥风格的2D平台游戏

这是一个使用Godot 4.4.1创建的马里奥风格的2D平台游戏。

## 游戏特性

- **玩家控制**: 使用方向键移动，空格键跳跃
- **物理系统**: 重力、碰撞检测和平台跳跃
- **敌人AI**: 敌人会左右巡逻，玩家可以跳到敌人身上消灭它们
- **收集系统**: 收集金币获得分数
- **基本的游戏管理**: 分数系统和生命系统

## 控制方式

- **左右移动**: 方向键 ← →
- **跳跃**: 空格键
- **消灭敌人**: 从上方跳到敌人身上

## 游戏对象

- **玩家（红色方块）**: 主角，可以移动和跳跃
- **平台（棕色）**: 可以站立的平台
- **地面（绿色）**: 游戏世界的底部
- **敌人（紫色方块）**: 会左右移动的敌人
- **金币（黄色方块）**: 收集后获得分数

## 游戏玩法

1. 使用方向键控制玩家移动
2. 跳跃避开敌人或从上方踩到敌人消灭它们
3. 收集关卡中的所有金币
4. 如果从侧面撞到敌人，游戏会重新开始

## 文件结构

```
mariao/
├── scenes/
│   ├── Player.tscn          # 玩家场景
│   ├── Enemy.tscn           # 敌人场景
│   ├── Coin.tscn            # 金币场景
│   └── Level1.tscn          # 第一关场景
├── scripts/
│   ├── Player.gd            # 玩家控制脚本
│   ├── Enemy.gd             # 敌人AI脚本
│   ├── Coin.gd              # 金币收集脚本
│   └── GameManager.gd       # 游戏管理器
└── main.tscn                # 主场景
```

## 后续扩展建议

- 添加音效和背景音乐
- 创建更多关卡
- 添加不同类型的敌人
- 实现更复杂的游戏机制（生命系统、关卡切换等）
- 添加动画和视觉效果
- 实现存档功能

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc
