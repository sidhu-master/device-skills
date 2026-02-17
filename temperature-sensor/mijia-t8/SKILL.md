---
name: mijia-t8-sensor
description: 米家蓝牙温湿度计 T8/T8-E0E5 专用技能。读取蓝牙温湿度计的当前温度、湿度和电池电量数据。
manufacturer: Xiaomi
model: MiaoMiaoCe T8
---

# Xiaomi MiaoMiaoCe T8 Sensor Skill

## Quick Start

直接读取 HA API 获取传感器数据：

```bash
# 温度
curl -s -H "Authorization: Bearer $HA_TOKEN" \
  "$HA_URL/api/states/sensor.miaomiaoce_t8_e0e5_temperature"

# 湿度
curl -s -H "Authorization: Bearer $HA_TOKEN" \
  "$HA_URL/api/states/sensor.miaomiaoce_t8_e0e5_relative_humidity"

# 电池
curl -s -H "Authorization: Bearer $HA_TOKEN" \
  "$HA_URL/api/states/sensor.miaomiaoce_t8_e0e5_battery_level"
```

## Entity IDs

- **温度**: `sensor.miaomiaoce_t8_e0e5_temperature`
- **湿度**: `sensor.miaomiaoce_t8_e0e5_relative_humidity`
- **电池**: `sensor.miaomiaoce_t8_e0e5_battery_level`

## Configuration

需要在 TOOLS.md 或环境变量中配置：
- `HA_URL`: Home Assistant 地址 (例如 http://192.168.56.1:8123)
- `HA_TOKEN`: Home Assistant Long-Lived Access Token

## Usage Examples

- "现在温度多少？"
- "湿度是多少？"
- "室内环境怎么样？"
- "电池还有多少？"
