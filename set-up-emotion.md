## emotion setting
```bash
yarn add @emotion/react @emotion/styled
yarn add -D @emotion/babel-plugin
```

### edit `tsconfig.json`
```json
{
  "compilerOptions": {
    "jsxImportSource": "@emotion/react", // 이 부분만 추가
  }
}
```

### edit `vite.config.ts`
```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react-swc";

export default defineConfig({
  plugins: [
    react({
      jsxImportSource: "@emotion/react",
    }),
  ],
});

```