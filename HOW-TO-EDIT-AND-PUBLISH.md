# Your portfolio website: how to publish and edit it

Your website is made of these files. Keep them together:

```
index.html     ← your website (the Counsel design; you never need to touch this)
content.js     ← ALL your text: edit this one to update the site
assets/        ← your photos (hero.jpg = top background, portrait.jpg = About section)
other-designs/ ← the two designs you didn't pick, kept just in case. Do NOT upload this folder.
```

**Upload only:** `index.html`, `content.js` and the `assets` folder.

---

## Part 1: Put it online for free (GitHub Pages, about 10 minutes, one time only)

1. Go to **github.com** and create a free account. Choose your username carefully,
   because it becomes your web address. Example: username `chrisaghaji` gives
   `https://chrisaghaji.github.io`.
2. When you're signed in, click the **+** (top right), then **New repository**.
3. For **Repository name**, type exactly: `yourusername.github.io`
   (replace *yourusername* with your real GitHub username).
   Leave it **Public**, then click **Create repository**.
4. On the next page, click the link **"uploading an existing file"**.
5. Open the folder with your website files on your computer. Select **index.html**,
   **content.js** and the **assets** folder, and drag them all into the GitHub page.
   Wait until all files have uploaded.
6. Scroll down and click **Commit changes**.
7. Go to the repository's **Settings**, then **Pages** (left menu).
   Under *Branch*, choose **main** and **/ (root)**, then click **Save**.
8. Wait 1–2 minutes and open `https://yourusername.github.io`. Your site is live.

---

## Part 2: Edit your content later (from any browser, even your phone)

1. Go to github.com and open your `yourusername.github.io` repository.
2. Click **content.js**, then the **pencil icon ✏️** (top right of the file).
3. Change the text **between the quotes**. Examples:
   - New internship: copy one `{ period: ..., role: ..., org: ..., points: [...] },` line in
     `experience`, paste it at the top of the list, and change the words.
   - New article: add a block to `research` and paste the article's web address into `link: ""`.
4. Click **Commit changes**. The site updates within about a minute.

**Golden rules:** keep every `"quote"`, `,` comma and `[ ]` / `{ }` bracket.
If the page ever shows blank after an edit, a comma or quote is missing. Open the
**History** of content.js on GitHub and compare with the previous version.

### Changing a photo
Open the **assets** folder on GitHub, click **Add file → Upload files**, and upload your new photo
with the **same name** (`hero.jpg` or `portrait.jpg`). It replaces the old one.

### Adding your IBM badge
1. Open your badge on **credly.com** and copy its link. In content.js, paste it into
   `credentialUrl: ""`. A **Verify credential** button appears.
2. Optional: download the badge image, upload it to **assets** as `ibm-ai-badge.png`, and set
   `badgeImage: "assets/ibm-ai-badge.png"`.

### Adding a "Download CV" button
Upload a PDF of your CV to **assets** (for example `Christopher-Aghaji-CV.pdf`) and set
`cvFile: "assets/Christopher-Aghaji-CV.pdf"`. Tip: remove your home address from the public
version of your CV.
