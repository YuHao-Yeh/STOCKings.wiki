Every tab has its own address, so the browser's **back / forward buttons work normally**:

| Address | What you see |
| --- | --- |
| `localhost:8000/portfolio` | Holdings → Positions (`/overview` is the dashboard) |
| `localhost:8000/trades` | Trades |
| `localhost:8000/stock/14` | Stock detail, opening that instrument directly (`/chart/14` is its technical analysis) |
| `localhost:8000/yearly?year=2024` | Statistics by year, with 2024's detail expanded directly |
| `localhost:8000/login` | The sign-in page. When not signed in, opening any tab redirects here and returns to that page after signing in; when already signed in it goes straight to the main screen |

Where this is useful:

- **Screens you look at often can be bookmarked.** For example bookmark one instrument's stock detail, and one click takes you straight in.
- **Refreshing stays where you are** and does not jump back to the first tab.
- **The yearly detail pop-up closes with the back button**, so you need not look for the ✕ at the top right.

---

← [Import and export](Import-and-export) ｜ [Contents](Home-English) ｜ [FAQ](FAQ) →
