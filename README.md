# Mincraft_Relat

Minecraft 地形蓝图、投影文件和地图数据的管理仓库。服务于服务器建设、地图重建和内容迭代。

## 目录结构

```
├── blueprints/        # 蓝图/投影文件（.nbt, .schematic, .litematic）
│   └── vehicles/      #   载具类
│       └── 海旗鱼号/  #     飞艇投影 + 说明
│
├── maps/              # 地图数据（岛屿、区块、地形文件）
│   └── IslandMap/     #   岛屿地图
│
├── MythicMobs_Relat/  # MythicMobs 配置（暂存，待后续整理）
│
└── TEMPLATE.md        # 新增条目模板
```

## 使用约定

### 添加新内容

1. 确定内容类型（蓝图 → `blueprints/`，地图 → `maps/`，或其他新建大类）
2. 在对应大类下建子目录，每个项目一个独立目录
3. 数据文件 + `README.md` 放在同一目录下
4. 可参考 [TEMPLATE.md](TEMPLATE.md) 填写说明文档

### 命名规范

- 结构目录使用英文小写 + 连字符（如 `blueprints/vehicles/`）
- 内容文件和项目目录可使用中文（如 `海旗鱼号.nbt`）

### README 信息要求

每个条目的 README.md 需包含：
- 名称和类型
- 适用的 Minecraft 版本和模组
- 来源/创作者信息
- 使用说明（如有特殊步骤）
- 相关链接（视频、下载、教程）
