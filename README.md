# life-tasks-static

Public assets for pages outside the app, such as the Auth0 Universal Login page.
Served through jsDelivr straight from this repo:

`https://cdn.jsdelivr.net/gh/ysadilo/life-tasks-static@main/<path>`

| File | Use |
|---|---|
| `logo/logo.png` | Full logo (sun, lines, LIFE/TASKS), slate on transparent, 300×345. Auth0 logo. |
| `logo/favicon.svg` | Tab icon: sun and lines on the dark tile. Auth0 `favicon_url`. |
| `fonts/mulish.woff2` | Mulish variable font, weights 200–1000, Latin and Cyrillic. Auth0 font URL. |
| `fonts/OFL.txt` | Mulish licence (SIL Open Font License 1.1); keep it next to the font. |

jsDelivr caches `@main` for up to 12 hours (longer at the edge). After changing a file, either
purge it at https://www.jsdelivr.com/tools/purge or point Auth0 at a commit, e.g. `@<sha>/logo/logo.png`.
