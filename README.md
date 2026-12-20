# TypeScript Basics

![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)

Eight introductory TypeScript exercises completed as individual coursework in the GoIT React.js + Next.js 5.0 course.

## Topics

Type annotations, arrays and objects, literal unions, function parameters and return values, type aliases, generics, callbacks and typed asynchronous requests. The exercises preserve the starter JavaScript behaviour while adding types.

## Repository structure

- `src/` — the eight typed exercises and application entry point.
- `tsconfig.json` — TypeScript compiler settings.
- `index.html` — the Vite development page.

This repository is a set of source-code exercises, rather than a user-facing application. The main entry point is intentionally empty; a visual demo is not provided.

## Run and check

```bash
npm ci
npm run dev
npx tsc --noEmit
npm run build
```

## Technologies and credits

TypeScript and Vite. Exercise starter code is supplied by GoIT; the exercises focus on adding types without changing the original behaviour.
