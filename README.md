<img src="public/images/readme/ika-logo-tracker.gif" alt="Ikariam Island Tracker" width="100%" />

Unofficial tool to explore and analyze islands across multiple servers in [Ikariam](https://es.ikariam.gameforge.com) - the classic strategy game set in ancient Greece. This public repository holds the README and issues. The source code stays private to protect the game accounts used for data collection and to prevent misuse of the scraper.

Visit the live site at **[ikatracker.com](https://ikatracker.com)**.

---

## Features

**Explore & analyze**

- **Global island ranking** based on combined score, plus dedicated rankings for sawmills and special mines
- **Island table** with filters by world, mine type, wonder, free slots, Helios Tower, and more, and a button to open the same filters on the world map
- **Detailed island view** with stats, interactive world map and a players card: the 17 slots, players by state, the highest town hall and every city with its owner
- **Mine level distribution charts** by resource type
- **Tracked worlds dashboard** with last scrape time, session status and data freshness per server
- **World bonuses** - The bonuses and maluses of every lobby world, grouped by community, also usable as a filter in the island table
- **What's new** - Changelog page with every update
- **Multi-language UI** in 28 languages, with dark, light and Ikariam themes

**Atlas - Search, rankings & maps**

- **Detailed search** - Any player, alliance or city, with name suggestions as you type: stats, cities, members and score breakdown, plus evolution charts: scores, ranking position, states, names and alliances for players; total score, members, joins and leaves for alliances; the day each town hall level was reached for cities
- **Player ranking** and **Alliance ranking** - Cross-server leaderboards
- **Server ranking** - Atlas of communities and worlds, with a **transfer eligibility checker** (exact gap to the top-50 cutoff in every world), a **ranking by population** and a **population evolution** chart per world
- **Player comparator** - Pick up to 10 players and see who leads in each score, plus a historical chart (absolute or growth %) tracking their score evolution over time
- **Recent inactives** and **Recent vacations** - Players inactive or on vacation right now, ranked by time in that state, with total points and alliance
- **Pillory** - Every player ever banned, ranked by total days banned, with how many separate bans and their current state, an alliance filter and a map view
- **Interactive world map** per server with player, alliance, state, resource, wonder and level filters, area selection and a list of the matching cities
- **Heatmap** - How full every island is, averaged across all servers (Ares worlds apart), with community, world, bonus, resource and wonder filters and a list of the fullest islands
- **Inactivity radar** - Inactive/banned cities within a map area
- **Pirate radar** - Pirate fortresses in range of any island, and the fortress level needed to reach it
- **Trade map** - Branch-office trade ranges across the map, plus a ship cost calculator

**Agora - Calculators**

- **Building calculator** - Accumulated building costs and time, with reducers, multi-level upgrades, a reorderable queue and a per-building breakdown
- **Military calculator** - Army and fleet composition, upkeep and general bonuses
- **Units training time** - How long troops and ships take, from your barracks and shipyard level, including world bonus and government form
- **Abyssal Ambush** - Damage and estimated rewards for the event, with editable coefficients, a countdown to the next event and past editions
- **Wall destruction** - Simulate siege attacks against a wall round by round, with ammunition and unit rotation
- **Production calculator** - Sawmill and special-mine output, workers and upgrade times, plus the upgrades in progress on every server
- **Research calculator** - Research points earned from researches
- **Unit upgrades** - Upgrade costs for troops, ships and trade ships by workshop level, with gold, crystal and time added up for every chosen upgrade
- **Wonder regeneration** - Miracle cooldowns from faith and theocracy, plus wonders being upgraded and free wonder slots on every server

**Account**

- **Favourites** - Players, alliances, islands and servers, one click away
- **Notifications** - Your own alerts on favourites (free slots on an island, a player going inactive, an alliance's members…), in an inbox and as Discord direct messages from the IkaTracker bot
- **Discord** - Link your account to get your role on the IkaTracker Discord server
- **Default server** - Pages with a server filter open on your world
- **Supporter points** - Donations give points, with a public supporters ranking

---

## Data collection

Each tracked world is scraped from its public Ikariam pages (rankings, world map, island and city views) using authenticated game sessions. The result is stored and served as a read-only dataset, refreshed on a schedule - the public site never scrapes on its own, it only displays the stored data.

Want a world added, or spotted something off? [Open an issue](https://github.com/enrtorgil/ikariam-tracker/issues).

---

## Supporting this project

This project is not affiliated with Gameforge. All in-game data belongs to their respective owners.

If you'd like to support the project:

- **[PayPal](https://paypal.me/enrtorgil)** - direct donation  
- **[Buy me a coffee](https://www.buymeacoffee.com/uEYSGKJaAO)** - no signup required  
- **[Ko-fi](https://ko-fi.com/enrtorgil)** - no platform fees  
- **[GitHub Sponsors](https://github.com/sponsors/enrtorgil)** - support the developer

---

## Community

Found a bug? Spotted a translation error? Have an idea, or a world you'd like added? [Open an issue](https://github.com/enrtorgil/ikariam-tracker/issues) or join the [Discord server](https://discord.gg/7rmctespEx).

"Ikariam" is a registered trademark of Gameforge 4D GmbH. This project is not affiliated with, endorsed by, or sponsored by Gameforge.

---

<div align="center">

**Built with ❤️ using Laravel**

⭐ If you find this project useful, consider starring the repository

</div>
