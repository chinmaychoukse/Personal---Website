# My personal website

A simple personal website made from three files: `index.html` (the content), `styles.css` (the look) and `script.js` (small extras like the mobile menu and fade-in animations). There is nothing to install and no build step.

```
website/
├── index.html      ← all your text lives here
├── styles.css      ← colours, fonts, layout
├── script.js       ← mobile menu, scroll animations
├── images/         ← your photos go here
└── README.md       ← this guide
```

---

## 1. Open the site on your computer

1. Find the `website` folder on your computer.
2. Double-click `index.html`.
3. It opens in your web browser. That's it. It works offline too.

After you edit a file, save it and press **Refresh** in the browser (Cmd+R on Mac, Ctrl+R or F5 on Windows) to see the change.

> Tip: right-click `index.html` and choose **Open With** to pick a specific browser.

---

## 2. Put the project on GitHub

You only need to do this once. These steps use the GitHub website, so you don't need to use the command line.

1. Go to <https://github.com> and sign in.
2. Click the **+** in the top-right corner, then **New repository**.
3. Give it a name, for example `personal-website`.
4. Choose **Public** (or Private; Netlify works with both).
5. Leave "Add a README" **unticked** (you already have one). Click **Create repository**.
6. On the next page, click the link that says **uploading an existing file**.
7. Open your `website` folder, select **everything inside it** (`index.html`, `styles.css`, `script.js`, `README.md` and the `images` folder) and drag it all into the browser window.
   - Drag the *contents* of the folder, not the folder itself, so `index.html` sits at the top level of the repository.
8. Scroll down, type a short message like `First version`, and click **Commit changes**.

**Making changes later:** open the file on GitHub, click the pencil icon, edit, then **Commit changes**. Or use **Add file > Upload files** to replace files with your updated versions.

> Prefer the command line? From inside the `website` folder:
> ```
> git init
> git add .
> git commit -m "First version"
> git branch -M main
> git remote add origin https://github.com/YOUR-USERNAME/personal-website.git
> git push -u origin main
> ```
> GitHub Desktop (<https://desktop.github.com>) is another easy option.

---

## 3. Publish it on Netlify (free)

1. Go to <https://app.netlify.com> and sign up with your GitHub account.
2. Click **Add new project**, then **Import an existing project**.
3. Choose **GitHub** and allow Netlify to access your account if it asks.
4. Pick your `personal-website` repository.
5. On the settings screen:
   - **Branch to deploy:** `main`
   - **Build command:** leave it **empty**
   - **Publish directory:** leave it **empty** (or type `.`, which means the root of the project)
6. Click **Deploy**.
7. After a few seconds you'll get a link like `https://random-name-123.netlify.app`. Your site is live.

From now on, **every time you change something on GitHub, Netlify republishes the site automatically** within a minute or so.

**Optional:**
- Change the address: **Site configuration > Change site name** (for example `chinmay-choukse.netlify.app`).
- Use your own domain: **Domain management > Add a domain**.

**After you have your real address**, open `index.html` and replace every `https://your-site.netlify.app` with it (there are five, near the top). This makes link previews on LinkedIn and WhatsApp show your picture.

---

## 4. Edit your text and images

### Text
Open `index.html` in any text editor (TextEdit on Mac in plain-text mode, Notepad on Windows, or the free [VS Code](https://code.visualstudio.com)). Search for **`EDIT ME`** to jump to each spot:

| What | Where in `index.html` |
|---|---|
| Page title and description for Google and social previews | Top of the file, inside `<head>` |
| Name and tagline | `HERO` section |
| Bio and skills list | `ABOUT` section |
| Projects | `PROJECTS` section. Each `<article class="card">…</article>` is one card; copy a whole block to add one. Add a link where the `EDIT ME` comment in each card shows you how. |
| Jobs and education | `EXPERIENCE` section. Each `<li>…</li>` is one entry. |
| Email, LinkedIn, GitHub | `CONTACT` section. |

Only change the words between the tags. For example, in `<h1>Chinmay Choukse</h1>`, change only `Chinmay Choukse`.

The current text is a **first draft based on your background**. Check every line, especially numbers, before you publish.

### Images
Search `index.html` for **`IMAGE SWAP`**. Each comment says what the image is for.

| Placeholder file | Replace with | Ideal size |
|---|---|---|
| `images/profile.jpg` | Your headshot (already added) | Square, at least 600 × 600 px |
| `images/project-1.svg` to `project-6.svg` | Illustrations for each project card. Swap in a screenshot or a free photo from unsplash.com if you like | 16:9, e.g. 1200 × 675 px |
| `images/og-image.png` | The picture shown when someone shares your link | Exactly 1200 × 630 px |
| `images/favicon.svg` | The little icon in the browser tab (optional) | Square |

To swap an image:
1. Copy your new picture into the `images` folder, e.g. `images/project-1.jpg`.
2. In `index.html`, change the matching `src="images/project-1.svg"` to `src="images/project-1.jpg"`.
3. Update the `alt="…"` text so it describes your picture (screen readers read this aloud).

File names are case-sensitive on Netlify: `Profile.JPG` and `profile.jpg` are different files. Lowercase names with no spaces are safest.

### Colours and fonts
Open `styles.css`. The colours are at the very top under `COLORS`: one set for light mode and one for dark mode (the site follows the visitor's system setting automatically). Change `--accent` to switch the main teal colour.

The site uses each device's built-in system font, so nothing needs downloading. To use a custom font, put the `.woff2` file in a `fonts/` folder, add an `@font-face` rule at the top of `styles.css`, and change `--font`.
