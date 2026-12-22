# Getting started

This repo is [AI Job Search](https://github.com/ai-job-search-dev/ai-job-search) v2.4.0 plus two job portals. It drafts applications; **you** review and submit them. Nothing is ever sent for you.

## 0. Make this repo private first

`/setup` writes your name, contact details, work history and salary expectations into files git tracks (`CLAUDE.md`, `cv/main_example.tex`, the profile files). Before running it: GitHub > **Settings** > **General** > **Danger Zone** > **Change visibility** > **Private**.

The tracker, `documents/`, generated CVs and cover letters are gitignored. They never reach GitHub, which also means a cloud session loses them when it ends. Run this on your own computer for a real search, or download each finished PDF.

## 1. Install on your computer

You need [Claude Code](https://claude.com/claude-code), Python 3.10+, [Bun](https://bun.sh) and LaTeX. [SETUP.md](SETUP.md#latex-for-compiling-cvs-and-cover-letters) has the LaTeX steps for macOS, Linux and Windows. On Debian or Ubuntu:

```bash
sudo apt-get update && sudo apt-get install -y --no-install-recommends texlive-luatex texlive-latex-extra texlive-xetex texlive-fonts-extra texlive-fonts-recommended fontconfig poppler-utils
```

Then, from the repo root:

```bash
pip install pypdf openpyxl
```

```bash
python3 tools/install_portal_clis.py
```

## 2. Build your profile (once)

Put your CV (PDF) in `documents/cv/`, and optionally a LinkedIn PDF export in `documents/linkedin/`, then start `claude` in this folder and run `/setup`. Check what it wrote: every later CV is built from it.

## 3. The weekly loop

| Step | Command |
|---|---|
| Find postings | `/scrape` |
| Shortlist them | `/rank` |
| Draft a tailored CV and cover letter | `/apply <job URL or pasted text>` |
| Read both PDFs, then submit on the employer's site | you |
| Prepare for an interview | `/interview` |
| Record what happened | `/outcome` |

If a job page can't be fetched, paste its text into `/apply`.

## Job portals

| Portal | State | Notes |
|---|---|---|
| `freehire-search` | on | Tech roles, many countries. Run by one person, no uptime promise. |
| `linkedin-search` | **off** | Automated access is against LinkedIn's terms. To accept that risk, set `enabled: true` in `.agents/skills/linkedin-search/SKILL.md` and keep volume low. |

More boards are in [community-portals](https://github.com/ai-job-search-dev/community-portals), or use `/add-portal`. `/scrape` also uses web search.

## Updating

```bash
git remote add upstream https://github.com/ai-job-search-dev/ai-job-search.git
```

```bash
git fetch upstream --tags && python3 tools/check_upstream_updates.py
```

Then merge a release tag, for example `git merge v2.5.0`.
