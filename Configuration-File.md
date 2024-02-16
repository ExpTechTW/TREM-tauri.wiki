## Location

Configuration File is located at

- **Windows:** `%AppData%/tauri.trem.tw.com.exptech/config.json`
- **Linux:** `$XDG_CONFIG_HOME/tauri.trem.tw.com.exptech/config.json` or `$HOME/.config/tauri.trem.tw.com.exptech/config.json`
- **macOS:** `$HOME/Library/Application Support/tauri.trem.tw.com.exptech/config.json`

## Default Value

```json
{
  "api": {
     "key": "",
     "reportTableSize": 50,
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

## Schema

### api

| Key                   | Description                                                    | Default |
| --------------------- | -------------------------------------------------------------- | ------- |
| `api.key`             | The API key to use to interact with TREM services              | `""`    |
| `api.reportTableSize` | The amount of earthquake reports to load into memory           | `50`    |
| `api.cacheExpire`     | How long should local cache live (In days)                    | `60`    |
| `api.replayMode`      | How replay should be initiated with (`1` = file, `2` = fetch) | `1`     |

### audio

| Key                             | Description                                                            | Default          |
| ------------------------------- | ---------------------------------------------------------------------- | ---------------- |
| `audio.enabled`                 | Enable sound effect                                                    | `true`           |
| `audio.theme`                   | Theme of the sound effects (Possible values: `trem_default`, `jquake`) | `"trem_default"` |
| `audio.alwaysPlayWhenCancel`    | Should cancel sound be played when an EEW cancellation is issued?      | `false`          |
| `audio.alwaysPlayWhenIntensity` | Should intensity sound be played when any of the stations triggered?   | `true`           |
| `audio.alwaysPlayWhenPga`       | Should PGA sound be played when pga reaches each legend?               | `true`           |
| `audio.alwaysPlayWhenUpdate`    | Should update sound be played when an EEW update is issued?            | `true`           |

### behavior

This section explains configs under `behavior`
| Key                           | Description                                                  | Default |
| ----------------------------- | ------------------------------------------------------------ | ------- |
| `behavior.focusWindowWhenEew` | Show and focus the window when EEW is issued                 | `true`  |
| `behavior.flashWindowWhenEew` | Flashes the window and taskbar when EEW is issued or updated | `true`  |
| `behavior.alwaysOnTopWhenEew` | Make the window always on top when EEW is issued             | `false` |
| `behavior.alwaysOnTop`        | Make the window always on top                                | `false` |
| `behavior.streamMode`         | Enables Stream Mode which hides interactive UI effects       | `false` |
| `behavior.openExternal`       | Open URLs in external browsers                               | `false` |