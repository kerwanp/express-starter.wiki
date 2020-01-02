Dotenv is a Javascript library to parse and import `.env` file, you can find it in the `src` folder.

Usage:
```
// src/.env
DISCORD_TOKEN=xxxxxxxxx
```

```typescript
getDiscordToken(): string {
  return process.env.DISCORD_TOKEN;
}
```

More information : https://www.npmjs.com/package/dotenv