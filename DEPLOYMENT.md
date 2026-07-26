# Deploying Tahara — Complete Step-by-Step Guide

This guide assumes you know nothing about GitHub uploads or Cloudflare
Pages beyond having used them once for a plain HTML site. Follow the
numbers in order. Don't skip any.

You will do everything in your **web browser**. No terminal. No
installing anything.

---

## PART 1 — Get the project files onto your computer

1. You should already have a folder called `tahara` containing
   everything described in README.md (`index.html`, `package.json`,
   `src/` folder, etc.).
2. Confirm the folder looks right: open it and check you see these
   items directly inside it: `index.html`, `package.json`,
   `vite.config.js`, `tailwind.config.js`, `postcss.config.js`,
   `.gitignore`, `README.md`, a `src` folder, and a `public` folder.
   - **Success looks like:** 9 items total (7 files + 2 folders).
   - **Common mistake:** uploading a folder that contains another
     folder called `tahara` inside it (a "double-nested" folder).
     If you see `tahara/tahara/index.html`, move everything up one
     level so `index.html` is directly inside the top folder.

---

## PART 2 — Create the GitHub repository

3. Go to **github.com** and sign in.
4. Click the **+** icon in the top-right corner of the page, then
   click **New repository**.
5. In **Repository name**, type: `tahara`
6. Leave it set to **Public** (Cloudflare Pages' free tier works with
   either, but Public is simplest).
7. Do **NOT** tick "Add a README file" — you already have one.
8. Click the green **Create repository** button.
   - **Success looks like:** a mostly-empty page titled `tahara` with
     a box saying "Quick setup" and a link that says
     "uploading an existing file".

---

## PART 3 — Upload the project (no terminal needed)

9. On that same page, click **uploading an existing file** (it's a
   blue link in the grey box near the top).
10. A page opens with a big dashed box saying "Drag files here to add
    them to your repository".
11. Open your `tahara` folder on your computer. Select **everything
    inside it** (all files and both folders — `index.html`,
    `package.json`, all of it) — do NOT drag the outer `tahara` folder
    itself, drag its *contents*.
    - **How to select everything inside a folder:** open the folder,
      then press `Ctrl+A` (Windows) or `Cmd+A` (Mac) to select all
      items inside it.
12. Drag the selected items onto the dashed box on the GitHub page.
    - **Success looks like:** a list of files appears on the page,
      each with a small icon, e.g. `index.html`, `package.json`,
      `src/App.jsx`, `src/main.jsx`, and so on.
    - **Common mistake:** if you see only one item called `tahara`
      listed instead of many separate files, you dragged the outer
      folder instead of its contents. Click the **×** next to it to
      remove it, then redo step 11.
13. Scroll down to the box labelled "Commit changes". You can leave
    the default text as it is.
14. Click the green **Commit changes** button.
    - **Success looks like:** the page reloads and now shows your
      file list — `index.html`, `package.json`, `src`, `public`, etc.
      — sitting in the repository.

### What should NOT be uploaded

- Do **not** upload a `node_modules` folder if you ever see one appear
  on your computer (it's huge and Cloudflare creates it automatically).
  Your project folder shouldn't have one yet, so this likely won't
  come up — just don't worry if you never see it.
- Do **not** upload a `dist` folder for the same reason — Cloudflare
  builds this automatically.
  (The `.gitignore` file you uploaded already tells Git to skip these
  if they ever appear, so this is mostly a non-issue.)

---

## PART 4 — Connect Cloudflare Pages

15. Go to **dash.cloudflare.com** and sign in (or create a free
    account if you don't have one — click **Sign up**, it's free).
16. In the left sidebar, click **Workers & Pages**.
17. Click the blue **Create** button (top right), then choose the
    **Pages** tab.
18. Click **Connect to Git**.
19. If this is your first time, click **Connect GitHub**, and a
    Google/GitHub-style popup window will ask you to authorise
    Cloudflare. Click **Authorize Cloudflare**.
20. You'll now see a list of your GitHub repositories. Click on
    **tahara** (the one you just created), then click **Begin setup**.

---

## PART 5 — Build settings (the important part)

On the setup page, fill in exactly this:

21. **Project name:** leave as `tahara` (or change it — this only
    affects your free web address, e.g. `tahara.pages.dev`).
22. **Production branch:** leave as `main`.
23. **Framework preset:** click the dropdown and select **Vite**.
    - **Success looks like:** after selecting it, the Build command
      and Build output directory boxes fill in automatically.
24. **Build command:** should now show `npm run build`
    - If it's empty, type it in yourself exactly as written above.
25. **Build output directory:** should now show `dist`
    - If it's empty, type in exactly: `dist`
26. Leave **Root directory** as `/` (empty/default).
27. You do **not** need to add any environment variables — leave that
    section empty.
28. Click the blue **Save and Deploy** button.

---

## PART 6 — Watch it build

29. You'll land on a page showing a build log with lines of text
    scrolling by (this is Cloudflare doing the `npm install` and
    `npm run build` steps for you — the exact thing you never have to
    do yourself).
30. This takes 1–3 minutes.
    - **Success looks like:** a green banner or checkmark saying
      **"Success"** and a button/link like **Visit site**.
    - **If it fails (red X / "Failed"):** click on the failed step to
      expand the log and read the red error text. The two most common
      causes for a project like this:
      - **"Build output directory not found"** → go back to your
        Pages project settings, check **Build output directory** is
        exactly `dist` (all lowercase, no slashes).
      - **A missing file error mentioning `src/App.jsx` or similar**
        → go back to your GitHub repository and confirm the `src`
        folder actually contains `App.jsx` and `main.jsx` (Part 3,
        step 12's success check).
      After fixing it in GitHub (you can edit files directly in
      GitHub's browser editor), Cloudflare will automatically
      re-build — you don't need to click anything.

31. Click **Visit site**.
    - **Success looks like:** your Tahara app opens in a new tab, at
      an address like `https://tahara-xyz.pages.dev`, showing the
      "Welcome back" sign-in screen exactly like your screenshots.

---

## PART 7 — Making changes later

Any time you want to change something (a word, a colour):

1. Go to your `tahara` repository on GitHub.
2. Click into `src/App.jsx`.
3. Click the pencil icon (top right of the file view) to edit it
   directly in your browser.
4. Make your change, then scroll down and click **Commit changes**.
5. Cloudflare Pages automatically notices the change and rebuilds your
   site within a minute or two — no extra steps on your side.

---

## Final Checklist

```
□ Project folder confirmed correct (Part 1)
□ GitHub repository "tahara" created (Part 2)
□ All files uploaded to GitHub, showing as a proper file list (Part 3)
□ Cloudflare Pages connected to the GitHub repo (Part 4)
□ Framework preset set to Vite, build command npm run build, output dist (Part 5)
□ Build finished with a green "Success" (Part 6)
□ Visited the live site and it loaded correctly (Part 6)
□ Website is live and reachable at your *.pages.dev address
```

If every box is ticked, your app is live and free, and every future
change just needs an edit + commit on GitHub.
