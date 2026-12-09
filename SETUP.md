# Setup (2 minutes)

1. On GitHub create a **public** repo named exactly `Dharmendra7878` (same as your username). Do NOT add a README there.
2. Unzip this folder, then in it run:
   ```bash
   git init -b main
   git add .
   git commit -m "feat: profile README"
   git remote add origin https://github.com/Dharmendra7878/Dharmendra7878.git
   git push -u origin main
   ```
3. Repo → **Actions** → "Refresh profile cards" → **Run workflow** once. This fills the live stats/language cards
   (they show "—" until it runs) and then refreshes them daily.
4. Repo → Settings → Actions → General → Workflow permissions → **Read and write**.

## Customise
- Edit text, colours, projects, links in `profile/render.py`, then run `python profile/render.py`.
- Replace `profile/avatar.jpg` to change the header photo (or remove the `<image>` line in `header()`).
- Link the 4 project cards to exact repos by editing the `?q=` search links in `README.md`.
