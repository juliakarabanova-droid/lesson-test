# Project: Messenger UI (lesson-test)

## Overview
A static HTML+CSS messenger interface built from a Figma design. Deployed via GitHub Pages.

## Links
- **GitHub Repo**: https://github.com/juliakarabanova-droid/lesson-test
- **Live Site**: https://juliakarabanova-droid.github.io/lesson-test/
- **Figma Design**: https://www.figma.com/design/bz6ypMIk0W4TAJO0gfIka3/Untitled?node-id=2-9833

## Tech Stack
- Pure HTML + CSS (no frameworks, no JS)
- Google Fonts: Roboto (400, 500, 700)
- No build tools required — open `index.html` in browser

## File Structure
```
lesson-test/
├── index.html       # Full messenger layout
├── styles.css       # All styles
└── context.md       # This file — project knowledge base
```

## Git Config (local to this repo)
- **user.name**: juliakarabanova-droid
- **user.email**: juliakarabanova-droid@users.noreply.github.com
- **remote**: origin → https://github.com/juliakarabanova-droid/lesson-test.git
- **branch**: main

## Architecture / Layout

The app is a 3-column layout using flexbox (`display: flex; height: 100vh`):

### 1. Sidebar (`.sidebar`) — 72px wide
- Navigation icons (chat, contacts, profile, mail, stats, bookmarks)
- Colored badges with unread counts (green #04CB00, blue #2196F3)
- Add button + info button at bottom
- User avatar at the very bottom

### 2. Chat List Panel (`.chat-list-panel`) — 320px wide
- **Header**: title "Чаты" + search icon
- **Tabs**: "Все чаты" (active, green), "Новые 12", "Важные 8"
- **Section header**: "Личные переписки" + add button
- **Chat items** (`.chat-item`, 72px height each):
  - Елена Аверкова (pinned)
  - Анна Александровна (2 unread, blue avatar badge)
  - Контроль качества (group chat, КК initials, purple)
  - Сергей Иванов (ACTIVE / selected chat)
  - Ольга Никулина (draft message, red "Черновик:")
  - Новости (bell emoji, green icon avatar)
  - Тимур Петрович (ТП initials, blue, checkmark)
  - Сохраненные (bookmark icon)
  - Ольга Ивановская (photo avatar)
  - Виктория Толоконникова (ВТ initials, teal)

### 3. Chat Area (`.chat-area`) — flex: 1 (fills remaining)
- **Chat header** (64px): avatar + "Сергей Иванов" + "Онлайн" + action icons (call, search, dots)
- **Messages area** (`.messages`, background: #f0f0f0):
  - Outgoing text: "Добрый день! Работа практически завершена..." (14:10, double-check)
  - Outgoing text: "Можете, пожалуйста, подтвердить получение?" (15:25)
  - Outgoing file: "Финансовый_отчёт_Q3.pdf" 204 MB + text (15:26)
  - Outgoing voice: waveform bars, 00:22 duration (16:00)
  - System message: "Сегодня"
  - System message: "Вы удалили сообщение"
  - Incoming text: "Можете, пожалуйста, подтвердить получение?" (10:15) + thumbs up reaction
  - Incoming sticker: alien thumbs up (136x136)
  - Incoming forwarded: from "Анастасия Смирнова" about financial plan (11:35)
- **Input field** (`.chat-input`): attach icon, text input, image/emoji icons, mic icon

## Design Tokens (from Figma)
- **Primary green**: #04CB00
- **Text 90%**: rgba(0,0,0,0.9)
- **Text 50%**: rgba(0,0,0,0.5)
- **Text 40%**: rgba(0,0,0,0.4)
- **Borders**: rgba(0,0,0,0.08)
- **Messages bg**: #f0f0f0
- **Outgoing bubble**: #EAFFEA
- **Incoming bubble**: #FFFFFF
- **Blue accent**: #2196F3
- **Red (draft)**: #F44336
- **Font**: Roboto — 12px (time), 13px (preview/tabs), 14px (names), 15px (messages), 18px (header name), 20px (panel title)
- **Header shadow**: 0 1px 4px rgba(0,0,0,0.06)

## Image Assets (Figma CDN, expire in 7 days)
Assets are loaded directly from Figma API URLs in the HTML. These are temporary (7-day expiry). If images break, re-fetch from the Figma file node 2:9833.

Key avatar assets used:
- Sidebar user avatar: `3ee1154a-c536-4d42-854b-d8fb50e6d83f`
- Елена Аверкова: `66e8c050-9e80-4d22-9530-8d7d3c240b17`
- Анна Александровна: `d2a9fac4-60d1-4684-942c-4b94575dcd7b`
- Сергей Иванов: `d87b8ffc-fb79-4f84-8624-fda7d0e00336`
- Ольга Никулина: `0cd45eb5-8e53-436f-9f4b-f498fe0c783d`
- Ольга Ивановская: `97a7903d-f9f9-49b1-ac28-c703b7e75b60`
- Sticker (alien): `9a863b3d-6d2f-4067-8d03-e4994944787e`

## Changelog

### 2026-02-16 — Initial build
1. Created GitHub repo `lesson-test` via `gh repo create`
2. Cloned to `/Users/julia.karabanova/Desktop/cursor test lesson/lesson-test/`
3. Fetched Figma design context from node `2:9833` (fileKey: `bz6ypMIk0W4TAJO0gfIka3`)
4. Created `index.html` — full messenger layout with all 3 panels
5. Created `styles.css` — complete styling matching Figma design tokens
6. Configured git (local): user juliakarabanova-droid
7. Initial commit and push to `main`
8. Enabled GitHub Pages (legacy build from `main` branch, path `/`)
9. Live at: https://juliakarabanova-droid.github.io/lesson-test/
10. Created `context.md` — this project knowledge base file

## Notes for Future Sessions
- Read this file FIRST to understand the full project state
- No build tools needed — just edit HTML/CSS and push
- If Figma asset URLs expire, re-fetch from the Figma link above using `get_screenshot` or `get_design_context` with fileKey `bz6ypMIk0W4TAJO0gfIka3` and nodeId `2:9833`
- The user communicates in Russian
