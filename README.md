# ONE MOVE
A static, mobile-first chess microgame. No dependencies, API keys, backend or build step.

## Run locally
Install Python 3, open a terminal in this directory, and run `python3 -m http.server 8000`. Visit http://localhost:8000. Do not open index.html directly because browsers restrict ES modules on file URLs.

## Publish with GitHub Pages
1. Create a GitHub repository named `one-move`.
2. Upload all contents of this directory (not the enclosing directory) to the main branch. Ensure index.html is at repository root and assets/ is preserved.
3. In Settings > Pages, choose Deploy from a branch, main, / (root), then Save.
4. Open the deployment URL shown by GitHub Pages.

Alternatively deploy the same directory to any static host. No build command is required; publish the repository root.

## Custom domain
Purchase a domain from a registrar. In GitHub Pages settings enter your custom domain. For a subdomain such as play.example.com, create a CNAME DNS record pointing to YOUR-USERNAME.github.io (not a repository URL). For an apex domain, use the current A/AAAA records in GitHub's official documentation. Verify ownership, wait for DNS propagation and enable Enforce HTTPS. Do not commit a placeholder CNAME file.
Documentation: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

## Rules
White plays exactly one legal move per challenge. Attack: capture the named target; Master additionally requires the capturing piece not be attacked. Survive: remove the threat to the named piece, by moving it, capturing the attacker or blocking the attack; king challenges require escaping check. Multiple correct moves are accepted. Illegal attempts do not consume the move. A legal wrong move or timeout ends the level. Next advances regardless of result. The puzzle pool repeats after exhaustion. Rookie/Tactical/Master have 30/20/10 seconds. Timer can be disabled. XP = 100/200/300 plus 5 per remaining second, halved for hints. A failure resets the streak. Records are stored locally in the browser. Switching mode or difficulty resets the run; changing timer restarts the current challenge.

## Files and maintenance
- index.html: UI and metadata
- style.css: responsive styling
- app.js: game controller, timer, rendering and records
- engine.js: legal moves, attack detection, king safety and objectives
- puzzles.js: position layouts, target squares and instructions grouped by mode/difficulty
- assets/: 12 original classic-style vector pieces
- test.js: puzzle validation; run `npm test` with Node.js 18+ (no install needed)

## Scope
19 handcrafted puzzles. All start with White to move and no castling or en passant rights; those special moves are not implemented because the included positions do not require them. Promotion choices are implemented. This is not a full-match chess engine. No server-side accounts, analytics, anti-cheat, or shared leaderboard. Browser records are editable by users. The difficulty labels are editorial, not calibrated ratings. Automated puzzle validation is included; browser/device and live-host testing should be performed before launch.
