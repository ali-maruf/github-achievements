<div align="center">

# 🏆 GitHub Achievements

A small playground repo used to earn GitHub profile achievements the honest way: real issues, real pull requests, real merges.

![Achievements](https://img.shields.io/badge/achievements-in%20progress-8b5cf6?style=flat-square&logo=github)
![PRs](https://img.shields.io/github/issues-pr-closed/ali-maruf/github-achievements?label=merged%20PRs&style=flat-square&color=22c55e)

</div>

---

## 🎯 Achievements earned here

| Badge | Achievement | How it was earned |
|:---:|---|---|
| ⚡ | **Quickdraw** | Opened an issue and closed it within 5 minutes |
| 🦈 | **Pull Shark** | Got 2 pull requests merged |
| 👯 | **Pair Extraordinaire** | Merged a pull request with a co-authored commit |

## 🧭 Earn them yourself

**You need:** a GitHub account and the [GitHub CLI](https://cli.github.com/) (`gh auth login` once).

1. **⚡ Quickdraw**: open an issue and close it straight away.
   ```bash
   gh issue create --title "Quickdraw" --body "Closing right away."
   gh issue close 1
   ```
2. **🦈 Pull Shark**: make a branch, change something, open a PR and merge it. Do it twice.
   ```bash
   git checkout -b update-1
   echo "- Update 1" >> README.md
   git commit -am "Update README"
   git push -u origin update-1
   gh pr create --fill
   gh pr merge --merge --delete-branch
   ```
3. **👯 Pair Extraordinaire**: add a co-author line at the end of a commit message, then merge that PR.
   ```text
   Co-Authored-By: Friend Name <friend@example.com>
   ```
   The email must belong to a real GitHub account, and the person should actually have worked on the change.

> ⏳ Badges can take a few hours to show on your profile.

## 🛡️ Play fair

- ✅ Real issues, PRs and co-authors are fine.
- ❌ Fake accounts, bought stars or scripts that spam hundreds of PRs break GitHub's rules and can get an account suspended.

---

<div align="center"><sub>🎖️ See them on <a href="https://github.com/ali-maruf?tab=achievements">the profile</a></sub></div>
