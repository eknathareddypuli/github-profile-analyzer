# GitHub Profile Analyzer

What does your GitHub say about you? A score out of 100 and the fixes that raise it most.

**Live:** https://github-profile-analyzer.eknathalabs.com/

![Landing page](docs/home.png)
![Report (sample data)](docs/report.png)

## Features
- **Overview:** score, verdict, radar and the top three fixes
- **Fix it:** checklist with live score, what-if simulator, README gaps, profile README generator
- **Repos:** orbit view, freshness, languages, repo health
- **Share:** score card PNG, score badge, compare two users, roast or toast
- **Export and history:** PDF, JSON, score history saved in the browser
- **Quick actions:** Ctrl / ⌘ K
- **Motion:** live sample, score breakdown, fix payoff, repo details and more. Turned off for visitors who prefer reduced motion

## Scoring (100 points)
| Area | Points | Based on |
|---|---|---|
| Profile | 20 | name, bio, location, website, email, X handle, company |
| Reach | 25 | stars and forks on own repos, followers |
| Activity | 20 | public repos, repos pushed in 90 days, gists |
| Quality | 20 | share of own repos with description and topics, original repos |
| Community | 15 | followers, forks of other projects |

## Privacy and limits
Static page with no backend. It calls only the GitHub API and loads the avatar from GitHub.
GitHub allows 60 unauthenticated requests per hour; results are cached in the browser for an hour.
Score history stays in the browser. The optional README badge image is served by shields.io.

## Deploy
Push `index.html`, `og.png`, `CNAME`, `README.md` and `docs/` to the GitHub Pages branch. No build step.

Font: Inter Tight (SIL Open Font License 1.1), embedded in `index.html`.
