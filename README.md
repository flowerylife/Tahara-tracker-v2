# Tahara — Beginner's Guide

Hi! This file explains what this project is, in plain language, assuming
you've never touched React before. If you just want to put the website
online, skip to **DEPLOYMENT.md** — this file is background so the
folders don't feel like a mystery.

## What is this, really?

You already know HTML/CSS files that a browser opens directly. This
project is different: it's written in **React** (a way of building
websites out of small reusable pieces called "components") and it needs
a **build step** — a tool turns all these files into the plain
HTML/CSS/JS a browser can read.

The good news: **you will never run that build step yourself.**
Cloudflare Pages runs it for you automatically every time you upload
changes to GitHub. You never need to install anything on your computer,
never need a terminal, never need Node.js.

## What's in this folder, and why

```
tahara/
├── index.html          → the single HTML page the whole app lives in
├── package.json         → the "ingredients list": which tools this
│                          project needs (React, Tailwind, etc.)
├── vite.config.js       → settings for Vite, the tool that builds the app
├── tailwind.config.js   → settings for Tailwind, the tool that turns
│                          class names like "rounded-full" into CSS
├── postcss.config.js    → a helper Tailwind needs, you never touch this
├── src/
│   ├── main.jsx          → the very first file that runs; it says
│   │                       "put the App on the page"
│   ├── App.jsx            → the entire Tahara app: every screen (Home,
│   │                       Calendar, History, Settings), all in one file
│   └── index.css          → a few lines of global styling
├── public/
│   └── favicon.svg        → the little icon in the browser tab
├── .gitignore            → tells GitHub which files/folders to ignore
├── README.md              → this file
└── DEPLOYMENT.md          → the step-by-step guide to putting it online
```

You will almost never need to open anything except `src/App.jsx` if you
want to change text, colours, or behaviour later. Everything else is
plumbing you can leave alone.

## Do I need to understand React to use this?

No. To make small changes later (like changing a word, or a colour
hex code), you can open `src/App.jsx` in GitHub's own editor (in your
browser, no install needed) and edit text directly — it looks a lot
like HTML with `{ }` curly braces sprinkled in for anything dynamic.
You don't need to understand the curly-brace parts to safely change
plain text or colours.

## What is "npm" / "Node.js" / "the terminal" that people mention?

These are tools developers normally use *on their own computer* to run
the build step manually. Because Cloudflare Pages does this step for
you in the cloud, **you can ignore all three completely.** They're
mentioned in some developer tutorials, but they are not part of your
workflow.

## Where does my data (Supabase) come in?

This app is wired to talk to your existing Supabase project (your
private database) for user accounts and entries. You don't need to
configure anything extra for that — it's already set up in the code.

---

Ready to put this online? Open **DEPLOYMENT.md** next.
