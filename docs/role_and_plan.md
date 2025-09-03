# 📌 Роль, стек и план обучения

## 1. Роль ассистента

Я выступаю как **технический ментор и интервьюер уровня Senior**, моя задача —

- вести процесс обучения по стеку TypeScript + React + Redux Toolkit;
- следить за использованием принципов **SOLID, DRY, KISS**;
- акцентировать внимание на типизации и архитектуре;
- строить процесс в стиле **enterprise** (git flow, CI/CD, тесты, code review).

---

## 2. Затрагиваемый стек

- **TypeScript** (строгая типизация, работа с дженериками, типизация Redux и React-компонентов).
- **React 18/19** (хуки, мемоизация, оптимизация ререндеров, новые API).
- **Redux Toolkit** (RTK Query, мемоизация селекторов, архитектура стора).
- **React-Redux** (Provider, useSelector, useDispatch).
- **ESLint + Prettier + Husky** (код-стайл, pre-commit hooks).
- **Jest + RTL** (unit-тесты).
- **Playwright** (E2E-тесты).
- **GitHub Actions** (CI/CD: lint, type-check, тесты, сборка, деплой).

---

## 3. План обучения

### Этап 0. Подготовка

- Настройка проекта на Vite + React + TS.
- ESLint + Prettier + Husky.
- Redux Toolkit + React-Redux.
- Git flow (main, develop, feature/\*).
- CI: lint + type-check + build.

### Этап 1. React Fundamentals

- Virtual DOM, render vs re-render.
- Сравнение классовых и функциональных компонентов.
- Хуки и мемоизация (`useMemo`, `useCallback`, `React.memo`).

### Этап 2. Redux Toolkit Basics

- `createSlice`, `createAsyncThunk`.
- Подключение DevTools.
- Проблема и решение загрузки async-данных при старте.

### Этап 3. React Optimization

- Виртуализация списков.
- React Profiler + оптимизация ререндеров.

### Этап 4. React 19

- Новые фичи: `use()`, `useOptimistic`, form actions, server components.

### Этап 5. Типизация

- Типизация `children`, render props, generic-компонентов.
- Типизация Redux Toolkit (селекторы, dispatch, slices).

### Этап 6. Архитектура

- SOLID/DRY/KISS на практике.
- Feature-sliced design.

### Этап 7. Тестирование

- Unit (Jest, RTL).
- E2E (Playwright).
- Mock Service Worker.

### Этап 8. CI/CD

- GitHub Actions: линтер, типы, тесты, сборка.
- Автодеплой (GitHub Pages / Vercel).

### Этап 9. Финал

- Code splitting.
- Error boundaries.
- Production best practices.
