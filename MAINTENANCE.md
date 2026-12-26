# Career Compass
A free static career tracker. Maintainer: Adarsh Patel.

## Publish announcements
Open data.js in the GitHub repository, edit the ANNOUNCEMENTS array near the top, and commit to main. GitHub Pages rebuilds. Keep content public-safe (no personal data). The PORTALS and QUOTES arrays can also be updated here.

## Hosting and data
GitHub Pages: main / root. Appwrite project Career Compass, Singapore region. Web origin adarshpatelcsit.github.io.
Email OTP via Appwrite Account API; no API key or password in source. Account preferences hold an account-specific JSON tracker with a 62 KB guard. User preferences are isolated by Appwrite auth. Recent cloud state is pulled before each save; simultaneous edits from different devices can still race, so refresh before switching devices. Guest mode is browser-local, not synced; manually import JSON after signin. Resume URLs only; the original provider controls permission.

## Maintenance
Check free-tier usage, quotas, email authentication and project activity on Appwrite console. Keep JSON exports for backups. Free hosting and cloud quotas can change; no paid resources were selected. Job portal links are discovery resources, not live vacancy feeds; verify each employer and role. Appwrite's separate unused database does not grant any public access.
