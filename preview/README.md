# Preview — GitHub-fidelity local rendering

Each option renders through GitHub's Markdown API via [`grip`](https://github.com/joeyespo/grip), so badges, emojis, tables, and alignment match production.

## Ports

| Option | File | URL |
| :--- | :--- | :--- |
| 01 · Pit Wall | `options/01-pit-wall.md` | http://localhost:6001 |
| 02 · Agent Spec | `options/02-agent-spec.md` | http://localhost:6002 |
| 03 · Production Log | `options/03-production-log.md` | http://localhost:6003 |

## Start the servers

```bash
source .venv/bin/activate
grip options/01-pit-wall.md       0.0.0.0:6001 --browser &
grip options/02-agent-spec.md     0.0.0.0:6002 --browser &
grip options/03-production-log.md 0.0.0.0:6003 --browser &
```

## Restart (kill stale processes first)

```bash
pkill -f "grip options" || true
source .venv/bin/activate
grip options/01-pit-wall.md       0.0.0.0:6001 &
grip options/02-agent-spec.md     0.0.0.0:6002 &
grip options/03-production-log.md 0.0.0.0:6003 &
```

## Dark-mode check

- **Option A (in-browser):** open each port and toggle GitHub's theme via your browser's system appearance (macOS: System Settings → Appearance). grip inherits GitHub's CSS, so the preview follows your OS theme.
- **Option B (`?dark`):** append `?dark` to the URL (e.g. `http://localhost:6001/?dark`). Works on recent grip builds.

Verify each option reads cleanly on both light and dark before picking a winner.

## Rate-limit fallback

If grip hits GitHub's unauthenticated API rate limit (you'll see a 403 on badge rendering), authenticate:

```bash
gh auth token                     # prints your token
grip options/01-pit-wall.md 0.0.0.0:6001 --user zaid-cdlg --pass <token>
```
