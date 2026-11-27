# REL | Ragdoll Elite League — Website starter

## Open locally
Open `index.html` in a modern browser. No build step is required.

## Included
- Responsive dark / gold Modern Sports design
- English / Spanish language toggle
- Home, Fixtures, Tables, Clubs, Players, Stats, Rules, Discord
- 12 demo clubs in each division
- Single Round Robin schedule generator (11 matchdays, 66 fixtures per division)
- Demo admin panel to record scores and update standings automatically
- Demo player statistics editor
- Browser-local persistence using localStorage

## Before publishing
1. Replace the demo club names and demo player data with your real league data.
2. Add your Discord invite URL to the `href` of the `#discordLink` anchor in `index.html`.
3. Replace the demo season label.
4. Deploy the folder to GitHub Pages, Netlify, or another static host.

## Important limitations
This is a front-end prototype. Admin changes are saved only in the current browser via localStorage. There is no secure admin login, shared database, server-side validation, or automatic integration with Roblox / Discord. For a public live league, connect a backend (for example Supabase or Firebase), implement administrator authentication and role permissions, and route all approved match/player updates through that backend. Do not expose secret keys in client-side code.

## Competition rules represented
- Two divisions, 12 clubs per division
- Single Round Robin: 11 matches per club, 66 matches per division
- Points: win 3, draw 1, loss 0
- Tie-break order: points, goal difference, goals scored, then head-to-head (head-to-head is described but not yet fully computed for multi-way ties)
- 3 promoted from Division 2 and 3 relegated from Division 1 per season (manual season operation in this starter)
