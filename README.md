# Device Skills

[English](README-en.md) / 中文

---

Home Assistant 设备技能仓库。每个设备类型一个文件夹，按厂商+型号匹配。

## 目录结构

```
device-skills/
├── temperature-sensor/    # 温度湿度传感器
│   ├── SKILL.md         # 通用模板
│   └── mijia-t8/        # 米家具体实现
├── light/               # 灯
├── switch/              # 开关
├── fan/                 # 风扇/空气净化器
├── climate/             # 空调
├── sensor/              # 通用传感器
└── lock/                # 门锁
```

## 添加新设备

### 1. 通用模板

在设备类型目录下创建 `SKILL.md`：

```markdown
---
name: {device-type}
description: 通用 {设备类型} Skill
---

# {设备类型} Skill

## Quick Start

读取 HA API:

curl -s -H "Authorization: Bearer $HA_TOKEN" \
  "$HA_URL/api/states/$ENTITY_ID"
```

### 2. 具体型号

在设备类型目录下创建 `{厂商}-{型号}/` 子目录：

```
temperature-sensor/
├── SKILL.md              # 通用模板
└── mijia-t8/
    └── SKILL.md          # 米家 T8 具体实现
```

### 3. SKILL.md 字段说明

| 字段 | 说明 |
|------|------|
| name | Skill 名称 |
| description | 描述 |
| manufacturer | 厂商（可选，用于匹配）|
| model | 型号（可选，用于匹配）|
| device_type | 设备类型 |

## 使用方式

HA Manager 初始化时会自动从本仓库下载匹配的 Skill：

1. **精确匹配**: `{type}/{manufacturer}-{model}/SKILL.md`
2. **通用模板**: `{type}/SKILL.md`

例如：
- 米家温湿度计 T8 → `temperature-sensor/mijia-t8/SKILL.md`
- 通用温度传感器 → `temperature-sensor/SKILL.md`

## 与 HA Manager 配合

详见 [HA Manager](https://github.com/sidhu-master/Home-Assistant-Manager)

## 更新日志

详见 [CHANGELOG.md](CHANGELOG.md)
