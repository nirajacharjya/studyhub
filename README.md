# StudyHub

StudyHub is a responsive student productivity dashboard built with HTML, CSS, and vanilla JavaScript. Students can create a local account with their own profile, then manage their schedule, assignments, attendance, goals, coding progress, and projects.

## Run it

Run the folder on localhost with a static server (for example, VS Code Live Server), then open the local address. Sign-up uses the browser Web Crypto API, which requires localhost or HTTPS. No build step or package installation is needed.

## Publish with GitHub Pages

The included GitHub Actions workflow publishes the static site whenever changes are pushed to `main`. In the repository, open **Settings → Pages** and choose **GitHub Actions** as the build and deployment source. After the first successful workflow run, GitHub provides the public site URL in the Pages settings and workflow summary.

## Included

- Dashboard overview with weekly activity chart and upcoming deadlines
- Schedule and task completion tracking
- Assignment priorities, deadlines, and status updates
- Subject attendance totals, percentage calculations, and catch-up estimates
- Personal goals and progress tracking
- Local sign-up and sign-in with a per-browser student workspace
- LeetCode username verification and live public solved counts, refreshed at sign-in or on demand
- Project Vault with technology tags and repository/live links
- Student profile settings, browser notification permission, account sign-out, and workspace clear
- Responsive dark layout and empty states for a new student account

## Data and chart

Account records and app data are saved in browser LocalStorage. Passwords are stored as PBKDF2 hashes, but this is a classroom demonstration, not a production authentication system: accounts and data are local to one browser and can be removed or altered by someone with access to that browser. For multi-device accounts, add a hosted backend and database. LeetCode does not document a public API; StudyHub queries its public GraphQL profile endpoint through a CORS proxy because direct browser requests are blocked by CORS. This may stop working if LeetCode or the proxy changes. Only the public username is sent for lookup; never send LeetCode cookies or credentials. The weekly chart uses Chart.js from jsDelivr; the rest of the app works if the chart library is unavailable.

## Viva overview

Each local account owns one JavaScript state object for its student records. The `save()` function writes the active account and workspace to LocalStorage. Forms share a modal pattern for adding and editing entries. Attendance is calculated from present and absent totals, while the recovery estimate solves for the number of consecutive attended classes needed to meet the configured target. Sign-up verifies the LeetCode username and loads public profile stats; stats refresh at sign-in and with the refresh button.
