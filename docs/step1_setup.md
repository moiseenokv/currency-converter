# 🚀 Этап 1. Подготовка проекта

## 1. Инициализация

```bash
npm create vite@latest
# ✔ Framework: React
# ✔ Variant: TypeScript
cd <project>
npm install
```

---

## 2. Установка Redux Toolkit + React-Redux

```bash
npm install @reduxjs/toolkit react-redux
npm install -D @types/react-redux
```

Создай `src/store/index.ts`:

```ts
import { configureStore } from "@reduxjs/toolkit";

export const store = configureStore({
  reducer: {},
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

В `main.tsx`:

```tsx
import { Provider } from "react-redux";
import { store } from "./store";

<Provider store={store}>
  <App />
</Provider>;
```

---

## 3. ESLint + Prettier + Husky

```bash
npm install -D eslint@8 prettier   @typescript-eslint/parser @typescript-eslint/eslint-plugin   eslint-plugin-import eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-react-refresh   eslint-config-prettier husky lint-staged
```

`.eslintrc.cjs`:

```js
module.exports = {
  root: true,
  env: { browser: true, es2021: true, node: true },
  parser: "@typescript-eslint/parser",
  parserOptions: {
    ecmaVersion: 2022,
    sourceType: "module",
    ecmaFeatures: { jsx: true },
  },
  plugins: [
    "@typescript-eslint",
    "react",
    "react-hooks",
    "react-refresh",
    "import",
  ],
  extends: [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "plugin:import/recommended",
    "prettier",
  ],
  settings: {
    react: { version: "detect" },
    "import/resolver": {
      typescript: {},
      node: { extensions: [".js", ".jsx", ".ts", ".tsx", ".json"] },
    },
  },
  rules: {
    "react/react-in-jsx-scope": "off",
    "import/no-unresolved": [
      "error",
      { ignore: ["\\.svg$", "\\.css$", "^/vite.svg$"] },
    ],
  },
  ignorePatterns: ["dist"],
};
```

`.prettierrc`:

```json
{ "semi": true, "singleQuote": true, "trailingComma": "all", "printWidth": 100 }
```

Husky setup:

```bash
npx husky install
npm pkg set scripts.prepare="husky install"
npx husky add .husky/pre-commit "npx lint-staged"
```

`package.json`:

```json
"lint-staged": {
  "**/*.{ts,tsx,js,jsx}": "eslint --fix",
  "**/*.{ts,tsx,js,jsx,json,css,md}": "prettier --write"
}
```

---

## 4. TS-конфиги

Root `tsconfig.json` (references):

```json
{
  "files": [],
  "references": [
    { "path": "./tsconfig.app.json" },
    { "path": "./tsconfig.node.json" }
  ]
}
```

`tsconfig.app.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  },
  "include": ["src"]
}
```

`tsconfig.eslint.json`:

```json
{
  "extends": "./tsconfig.app.json",
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

---

## 5. GitHub Actions CI

`.github/workflows/ci.yml`:

```yaml
name: CI
on:
  push:
    branches: [develop, main]
  pull_request:
    branches: [develop, main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check:app
      - run: npm run build
      - run: npm test --if-present
```
