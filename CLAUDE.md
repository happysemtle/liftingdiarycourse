# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project Overview

Lifting Diary — a fitness/workout tracking app built with Next.js 16, React 19, TypeScript, and Tailwind CSS v4.

## Commands

- `npm run dev` — start dev server (localhost:3000)
- `npm run build` — production build
- `npm run lint` — run ESLint (flat config, eslint.config.mjs)
- `npm start` — serve production build

## Tech Stack

- **Next.js 16.2.2** (App Router) with React 19.2.4
- **Tailwind CSS v4** via `@tailwindcss/postcss` PostCSS plugin
- **TypeScript** (strict mode, `@/*` path alias → `./src/*`)
- **ESLint 9** flat config with `core-web-vitals` and `typescript` presets

## Architecture

- App Router: all routes under `src/app/`
- Root layout (`src/app/layout.tsx`) loads Geist and Geist Mono fonts
- No database, auth, or API routes configured yet — fresh `create-next-app` scaffold

## Important: Next.js 16 Breaking Changes

This project uses Next.js 16 which has breaking changes from earlier versions. **Always read the relevant guide in `node_modules/next/dist/docs/` before writing any code.** Key doc sections:
- `node_modules/next/dist/docs/01-app/` — App Router docs
- `node_modules/next/dist/docs/02-pages/` — Pages Router docs
- `node_modules/next/dist/docs/03-architecture/` — Architecture docs
