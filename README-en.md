# Device Skills

[English](README-en.md) / [中文](README.md)

---

Home Assistant Device Skills repository. Each device type has its own folder, matched by manufacturer + model.

## Directory Structure

```
device-skills/
├── temperature-sensor/    # Temperature/humidity sensor
│   ├── SKILL.md         # Generic template
│   └── mijia-t8/        # Xiaomi specific implementation
├── light/               # Lights
├── switch:              # Switches
├── fan:                 # Fans/air purifiers
├── climate:             # Air conditioners
├── sensor:              # Generic sensors
└── lock:                # Locks
```

## Adding New Devices

### 1. Generic Template

Create `SKILL.md` in the device type folder:

```markdown
---
name: {device-type}
description: Generic {Device Type} Skill
---

# {Device Type} Skill

## Quick Start

Read HA API:

curl -s -H "Authorization: Bearer $HA_TOKEN" \
  "$HA_URL/api/states/$ENTITY_ID"
```

### 2. Specific Model

Create `{manufacturer}-{model}/` subdirectory:

```
temperature-sensor/
├── SKILL.md              # Generic template
└── mijia-t8/
    └── SKILL.md          # Xiaomi T8 specific implementation
```

### 3. SKILL.md Fields

| Field | Description |
|-------|-------------|
| name | Skill name |
| description | Description |
| manufacturer | Manufacturer (optional, for matching) |
| model | Model (optional, for matching) |
| device_type | Device type |

## Usage

HA Manager automatically downloads matching Skills from this repository during initialization:

1. **Exact Match**: `{type}/{manufacturer}-{model}/SKILL.md`
2. **Generic Template**: `{type}/SKILL.md`

Example:
- Xiaomi Mijia T8 → `temperature-sensor/mijia-t8/SKILL.md`
- Generic temperature sensor → `temperature-sensor/SKILL.md`

## Integration with HA Manager

See [HA Manager](https://github.com/sidhu-master/Home-Assistant-Manager)

## Changelog

See [CHANGELOG.md](CHANGELOG.md)
