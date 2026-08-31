# 🛠️ Services & Control

← Back to [[Entities Reference|Entities-Reference]] · Next: [[Advanced Features|Advanced-Features]]

---

## ▶️ Mower Commands

**Service:** `indego.command`

```yaml
service: indego.command
data:
  command: mow          # Options: mow, pause, returnToDock
  mower_serial: "1234567890"   # optional
```

## 📅 Calendar Slot Configuration

**Service:** `indego.set_calendar_slot`

```yaml
service: indego.set_calendar_slot
data:
  slot: 1
  start: "08:00:00"
  end: "12:00:00"
  mower_serial: "1234567890"   # optional
```

## 🌦️ SmartMowing Control

**Service:** `indego.smartmowing`

```yaml
service: indego.smartmowing
data:
  enable: true
```

## 🚨 Alert Management

| Service | Parameters | Description |
|---|---|---|
| `indego.delete_alert` | `alert_index` (0 = newest) | Delete a specific alert |
| `indego.delete_alert_all` | — | Delete all alerts |
| `indego.read_alert` | `alert_index` | Mark a specific alert as read |
| `indego.read_alert_all` | — | Mark all alerts as read |

## 🗺️ Download Lawn Map

**Service:** `indego.download_map`

Downloads the current map to `www/indego_map_<serial>.svg`.

---

**Next step:** explore [[Advanced Features|Advanced-Features]] like stuck detection and OAuth internals.
