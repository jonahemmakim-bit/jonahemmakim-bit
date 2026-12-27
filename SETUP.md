# 🌿 Putting your profile live (about 10 minutes)

Your README and banner are done for **jonahemmakim-bit**. Do everything below on **github.com** while signed in.

## 1. Create the special repo
1. Click the **+** in the top-right corner, then **New repository**.
2. **Repository name:** type exactly `jonahemmakim-bit`.
   A green note should appear: *"jonahemmakim-bit/jonahemmakim-bit is a ✨special✨ repository…"*. That means it's right.
3. Leave the description empty.
4. Choose **Public**. It has to be public to show on your profile.
5. Turn on **Add a README**. You'll replace it in step 2, but it sets the repo up so uploading works.
6. Click **Create repository**.

## 2. Upload the files
1. In the new repo, click **Add file**, then **Upload files**.
2. Open the folder with your files and drag these three items into the browser window together:
   - `README.md`
   - the `art` folder (the divider and two banner files)
   - the `.github` folder (the snake workflow)
3. Scroll down, type a message like `Add profile README`, leave **Commit directly to the main branch** selected, and click **Commit changes**.
4. The repo should now show `.github`, `art` and `README.md`.

**If `.github` didn't upload** (some browsers skip folders that start with a dot):
**Add file → Create new file**, type `.github/workflows/snake.yml` as the name (the slashes make the folders),
paste in everything from `snake.yml`, then **Commit changes**.

## 3. Start the snake 🐍
1. Click the **Actions** tab.
   Uploading in step 2 usually starts **Generate contribution snake** on its own. If a run is already listed, wait for it.
2. If nothing is running: click **Generate contribution snake** on the left, then **Run workflow** on the right, then the green **Run workflow** button.
3. Wait about a minute for a green ✓.
   - **Red ✗?** Go to **Settings → Actions → General → Workflow permissions**, pick **Read and write permissions**, click **Save**,
     then back in **Actions** open the failed run and click **Re-run all jobs**.

## 4. Check your profile
1. Go to `github.com/jonahemmakim-bit`. The README now sits at the top of your profile.
2. The snake can take a few minutes to appear the first time while GitHub's image cache catches up.
3. To see the light version too: profile picture → **Settings → Appearance**, and switch between light and dark.

## 5. Polish for recruiters (this matters more than the README)
- **Pin your best repos:** on your profile, **Customize your pins**, tick up to 6, **Save pins**.
- **Describe each repo:** open the repo, click ⚙️ next to **About**, write one line. `castbench` and `lysozyme-md` have none right now.
- **Fill in your profile:** **Edit profile** under your picture. Add a real photo, a short bio, your location, and your LinkedIn
  (`https://www.linkedin.com/in/jonah-kim-47a013252/`) under social accounts.

---
The banner came from https://mikewall.dev/tools/github-banners (Profile README → Animated → Contribution Wave,
"Jonah Kim", "Exploring climate, data & code", accent `#52b788`). You can remake it there any time.
X, Instagram, TikTok and YouTube badges are commented out in the README's socials section if you want to turn any on later.
