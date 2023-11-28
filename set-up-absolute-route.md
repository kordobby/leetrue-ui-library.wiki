## absolute route

### edit `tsconfig.json`
```json
{
  "compilerOptions": {
    ...
    "baseUrl": "./src",
    "paths": {
      "@/*": ["src/*"]
    },
  },
  ...
}
```

### install plugin
```bash
yarn add -D vite-tsconfig-paths
```

### edit `vite.config.ts` file
```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react-swc";
import tsconfigPaths from "vite-tsconfig-paths";

export default defineConfig({
  plugins: [
    react(),
    tsconfigPaths(),
  ],
});

```