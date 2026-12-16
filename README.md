# Fixly 報修管理

這是對接既有 Supabase schema 的前端起始版本，使用 `tickets` 與 `profiles` 資料表。

## 啟用 Supabase

`config.js` 已放入本機預覽設定。部署到公開 repository 前，請確認這個檔案只包含 publishable key，不要放入 Secret key：

```js
  window.FIXLY_SUPABASE_URL = "你的 Supabase Project URL";
  window.FIXLY_SUPABASE_ANON_KEY = "你的 anon public key";
```

未設定時會以預覽模式開啟，不會向 Supabase 發送請求。
