## Location

Configuration File is located at

- **Windows:** `%AppData%/tauri.trem.tw.com.exptech/settings.json`
- **Linux:** `$XDG_CONFIG_HOME/tauri.trem.tw.com.exptech/settings.json` or `$HOME/.config/tauri.trem.tw.com.exptech/settings.json`
- **macOS:** `$HOME/Library/Application Support/tauri.trem.tw.com.exptech/settings.json`

## Schema

```ts
interface DefaultConfigSchema {
  api: {
    key: string;
    cache: boolean;
    cacheExpire: number;
    replayMode: number;
  };
  behavior: {
    showWindowWhenEew: boolean;
    flashWindowWhenEew: boolean;
    alwaysOnTopWhenEew: boolean;
    alwaysOnTop: boolean;
    streamMode: boolean;
    openExternal: boolean;
  };
  location: {
    lng: number;
    lat: number;
  };
  audio: {
    enabled: boolean;
    theme: string;
    alwaysPlayWhenCancel: boolean;
    alwaysPlayWhenIntensity: boolean;
    alwaysPlayWhenPga: boolean;
    alwaysPlayWhenUpdate: boolean;
  };
}
```