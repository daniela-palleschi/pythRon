# pythRon

A Quarto web book comparing R and Python syntax and workflows, developed for the **ZAS Pythonistas** learning group at Leibniz-ZAS. This README currently serves as a workflow reminder for me.

---

## Repository structure

```
pythRon/
├── zas/           ← ZAS Pythonistas content (git subtree, see below)
│   ├── README
│   └── sessions/
└── ...            ← pythRon book content
```

The `zas/` folder is not a regular subdirectory — it is a **git subtree** linked to the shared ZAS Pythonistas GitHub repo. Changes made there can be pushed back to that repo and pulled from it independently.

---

## Git subtree workflow

### Background

A git subtree lets you embed one repository inside another without the complexity of submodules. The ZAS Pythonistas repo lives inside `pythRon/zas/`, but retains its own independent history on GitHub. You can sync in both directions.

### One-time setup (already done)

These steps were run once to establish the link. No need to repeat them.

```bash
# Inside the pythRon folder, add the ZAS repo as a named remote
git remote add zas ../zas-pythonistas

# Pull ZAS content into the zas/ prefix (squash collapses ZAS history into one commit)
git subtree add --prefix=zas zas main --squash
```

### Day-to-day commands

**Pull latest changes from the ZAS `main` branch into pythRon:**
```bash
git subtree pull --prefix=zas zas main --squash
```

**Push changes made in `zas/` back to the ZAS `main` branch:**
```bash
git subtree push --prefix=zas zas main
```

**Push changes to a specific branch on the ZAS repo:**
```bash
git subtree push --prefix=zas zas my-branch-name
```

This pushes only the commits that touched `zas/` to the named branch on the ZAS remote. You can then open a pull request from that branch on GitHub as usual.

> [!NOTE]
> `git subtree push` rewrites history to extract only the relevant commits, which can be slow on large repos. For the ZAS repo this is unlikely to be an issue.

**Normal pythRon commits work as usual** — stage and commit from anywhere in the repo:
```bash
git add .
git commit -m "your message"
git push origin main
```

Changes inside `zas/` are committed to pythRon's history like any other file. The subtree push/pull commands are only needed when you want to explicitly sync with the ZAS GitHub repo.

---

## Remotes at a glance

| Remote name | Points to                        | Used for                        |
|-------------|----------------------------------|---------------------------------|
| `origin`    | github.com/yourname/pythRon      | pythRon book content            |
| `zas`       | ../zas-pythonistas (local clone) | syncing the `zas/` subtree      |

> The `zas` remote points to your **local clone** of the ZAS repo, not directly to GitHub. Make sure the local ZAS clone is up to date (`git pull` inside it) before running subtree commands.