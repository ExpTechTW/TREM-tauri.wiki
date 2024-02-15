## Location

Configuration File is located at

- **Windows:** `%AppData%/tauri.trem.tw.com.exptech/settings.json`
- **Linux:** `$XDG_CONFIG_HOME/tauri.trem.tw.com.exptech/settings.json` or `$HOME/.config/tauri.trem.tw.com.exptech/settings.json`
- **macOS:** `$HOME/Library/Application Support/tauri.trem.tw.com.exptech/settings.json`

## Schema

```json
{
  "api": {
     "key": "",
     "cache": false,
     "cacheExpire": 60,
     "replayMode": 1
  },
  "audio": {
     "enabled": true,
     "theme": "trem_default",
     "alwaysPlayWhenCancel": false,
     "alwaysPlayWhenIntensity": true,
     "alwaysPlayWhenPga": true,
     "alwaysPlayWhenUpdate": true
  },
  "behavior": {
     "focusWindowWhenEew": true,
     "flashWindowWhenEew": true,
     "alwaysOnTopWhenEew": false,
     "alwaysOnTop": false,
     "streamMode": false,
     "openExternal": false
  },
  "location": {
     "area": "",
     "station": ""
  },
  "system": {
    "startWithSystem": false,
    "quiet": false,
    "closeToTray": true
  }
}
```