# Fundationbufull

一个 Forge 1.20.1 玩家饰品模组。提供 Player Immortal Charm（玩家无敌饰品），免疫所有伤害、负面效果、装备破坏，附带飞行/水上行走/岩浆行走/反伤等功能。

## 物品

仅一个物品，在创造模式标签 **Fundationbufull** 中获取：

| 物品 | ID | 配方 |
|------|-----|------|
| **Player Immortal Charm** | `player_immortal_bauble` | ❌ 无配方，仅 `/give @p fundationbufull:player_immortal_bauble` 或创造模式 |

**佩戴位置**：Curios charm/belt/back 槽位，或主手/副手/背包任意位置均可生效

## 功能

### 核心防护（无需配置，一直生效）

| 功能 | 说明 |
|------|------|
| **完全免伤** | 取消所有伤害包括 `/kill`，包括弹幕模组、L2Hostility 等任何通过 `hurt()` 的伤害 |
| **常驻 Buff** | 饱和 IV、再生 II、吸收 IV、防火、水下呼吸、抗性 IV |
| **负面免疫** | 清除全部原版 DEBUFF + 动态检测清除各类模组负面效果 |
| **100% 抗击退** | 强制抗性 + 事件拦截 |
| **装备修复** | 每 tick 把装备耐久修满（防腐蚀/侵蚀） |
| **附魔保护** | 恢复被禁用的附魔（防 dispell） |
| **物品解封** | 自动解封被封印的物品（防 ragnarok） |
| **效果反射** | 怪物施加的负面效果反弹回攻击者自身（5秒内有效） |
| **反伤** | 倍率可调，将伤害反射为魔法+爆炸伤害，攻击者着火+闪电 |

### 可配置功能（右键空气打开 GUI）

| 功能 | 默认 | 范围 | 说明 |
|------|------|------|------|
| **飞行** | ON | ON/OFF | 创造模式飞行（非创造下也能飞） |
| **飞行速度** | 1.0x | 0.5x ~ 50x | 调节飞行速度 |
| **缓降** | OFF | ON/OFF | 慢落效果 |
| **夜视** | OFF | ON/OFF | 夜视效果 |
| **闪电** | ON | ON/OFF | 反伤时劈雷 |
| **反伤倍率** | 1.0x | 0x ~ 50x | 反伤伤害倍率 |
| **水上行走** | OFF | ON/OFF | 水中不下沉 + 海豚加速 |
| **岩浆行走** | OFF | ON/OFF | 岩浆中不下沉 |
| **地面速度** | 1.0x | 0.5x ~ 50x | 地面移动速度倍率 |

### 兼容性

| 模组 | 防护 |
|------|------|
| **L2Hostility** | 全防护：所有效果清除 + 反射、装备耐久/附魔/封印恢复 |
| **L2Complements** | flame/ice/curse/stone_cage 效果清除 |
| **Youkai-Homecoming** | 弹幕伤害取消，全免疫 |
| **任何通过 `hurt()` 造成伤害的模组** | 完全免疫 |

## 命令

```
/give @p fundationbufull:player_immortal_bauble
```

## 构建

JDK 17、Gradle 7.6.3（wrapper 已包含）

```powershell
.\gradlew.bat build
```

输出：`build/libs/fundationbufull-1.0.0.jar`

## 依赖

- [Minecraft Forge](https://files.minecraftforge.net/) 47.3.33+
- [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios) 5.14.1+

所有 L2Hostility/Youkai-Homecoming/L2Complements 防护均为**软依赖**——无需安装这些模组也能正常使用，没装时对应防护代码自动跳过。

## 许可

MIT License
