# ⚙️ Configuration

← Back to [[Authentication]] · Next: [[Entities Reference|Entities-Reference]]

---

## Adding the Integration

1. Go to **Settings → Devices & Services → Add Integration**
2. Search for **"Bosch Indego"**
3. Click **Create**
4. Follow the authentication flow (browser extension required — see [[Authentication]])
5. All sensors will appear as "Unused entities"

> 🔁 You can add this integration multiple times if you own several mowers.

## Optional Configuration Options

Accessible via **Settings → Devices & Services → Bosch Indego → Configure**

| Option | Description |
|---|---|
| 🕵️ **Custom User Agent** | Useful if Bosch Cloud blocks requests. Alternatives: `HomeAssistant/Indego` or `HA/Indego` |
| 🚜 **Expose as Lawn Mower** | Enables the native Home Assistant Lawn Mower entity *(recommended)* |
| 🧹 **Expose as Vacuum** | Enables legacy Vacuum entity for backward compatibility |
| 🚨 **Show All Alerts** | Stores all historical alerts *(use sparingly — entity registry limits apply)* |

---

**Next step:** browse the full [[Entities Reference|Entities-Reference]].
