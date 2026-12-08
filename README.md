# SCUM 快速制作 Mod

## 下载

[直接下载模组 ZIP](https://raw.githubusercontent.com/shisanliuli/scum-quick-crafting-mod/main/%E5%BF%AB%E9%80%9F%E5%88%B6%E4%BD%9C.zip) · [查看仓库中的发布包](https://github.com/shisanliuli/scum-quick-crafting-mod/blob/main/%E5%BF%AB%E9%80%9F%E5%88%B6%E4%BD%9C.zip)

## 发布包

`快速制作.zip` 包含 `pakchunk907-快速制作_P.pak`。Mod 将 260 个带明确制作时长的物品制作配方统一减半。原本每个技能档都是 6 秒的配方，修改后每档都是 3 秒。原配方档位间的时长差异会保留。

为让配方按 Engineering 等级选择技能档位，260 个计时配方的 `RelevantSkill` 指向 `EngineeringSkill`。其中 154 个原先关联 Survival、Demolition、Rifles 或 Medical。该技能字段也参与配方的其他技能档位数据，经验或品质计算可能随之使用 Engineering。

10 个没有显式 `Duration` 的即时配方、放置建筑配方和烹饪配方不包含在调速范围内。

## 安装

解压 ZIP，将其中的 PAK 复制到 `SCUM\Content\Paks\~Mods`，并使用带 `-fileopenlog` 的启动方式启动游戏。卸载时删除该 PAK。

## 验证状态

发布包已通过 PAK 目录与资产读写校验。游戏内制作计时尚未实测。



