<h1 align="center">The Sunshine Trail</h1>

> **Archived.** The map is finished and the site is still up, but I'm not developing it anymore. In December 2026 I cut back to the projects I'm actively working on, and this wasn't one of them.

<p align="center">
  <strong>Mountain communities. Outdoor adventures. Cold beer.</strong>
</p>

<p align="center">
  <a href="https://thesunshinetrail.com"><img src="https://img.shields.io/badge/Live_Site-thesunshinetrail.com-f5a542?style=flat-square" alt="Live Site"></a>
  <a href="RIGHTS.md"><img src="https://img.shields.io/badge/reuse-all_rights_reserved-f5a542?style=flat-square" alt="All rights reserved"></a>
  <a href="https://www.buymeacoffee.com/oliverames">
    <img src="https://img.shields.io/badge/Buy_Me_a_Coffee-support-f5a542?style=flat-square&logo=buy-me-a-coffee&logoColor=white" alt="Buy Me a Coffee">
  </a>
</p>

---

The Sunshine Trail is an interactive map I made as an independent campaign concept for Lawson's Finest Liquids. It follows a 791-mile route from Waitsfield, Vermont to Asheville, North Carolina, built around outdoor adventure and community organizations.

> "Explore the sunshine spots from Waitsfield, Vermont to Asheville, North Carolina. Discover retailers, hiking trails, river put-ins, and the community organizations we support along the way."

**Live Site:** [thesunshinetrail.com](https://thesunshinetrail.com)
**GitHub Pages:** [oliverames.github.io/sunshine-trail](https://oliverames.github.io/sunshine-trail/)

This project has received approval for its current use. I developed it independently and still operate the site. The repository is not open source; read [RIGHTS.md](RIGHTS.md) before reusing anything here.

## Why this exists

The Sunshine Trail is a campaign concept I developed for Lawson's Finest Liquids, a Vermont-based craft brewery known for their flagship Sip of Sunshine IPA and deep commitment to community impact. As Lawson's expands into the North Carolina and Virginia markets, this interactive experience visualizes that expansion not as a corporate rollout, but as **Vermont values traveling south**.

I created this outside the interview prompt because I wanted to show how I think about campaigns and brand storytelling. It is still a prototype, and the public site now labels modeled data and form behavior plainly.

## Run it locally

The site has a password screen. To serve it from your own machine:

```bash
npm install
npm run serve      # http://localhost:3000
npm test           # Playwright tests
```

## What's on the map

The map showcases the Lawson's locations I was able to identify, including breweries, tasting rooms, retailers, bars, and restaurants. It places them alongside hiking trails, river put-ins, community partners, and DC fast chargers on a scenic road trip route. Every element is designed to reinforce Lawson's brand promise: **"Finest. Freshest. Always Kept Cold."** You can search the locations, filter them by category, jump to community partners by state and show the road trip route with DC fast chargers along it. The header hides three Easter eggs, and the signup form is a prototype that doesn't send or store anything. The impact figures are modeled projections, not live reporting.

## More detail

| Document | What's in it |
|---|---|
| [Features](docs/features.md) | Header interactions, map behavior, popups, filters, the route and the signup prototype |
| [The campaign](docs/campaign.md) | Strategy, brand reasoning, content sources and campaign potential |
| [Technical notes](docs/technical.md) | Stack, responsive design, privacy, SEO, hosting, testing and smaller design decisions |

## Project Status

The prototype is stable enough to demonstrate, but it is not cleared for production or third-party reuse.

**What would change for production:**
- Approved data feeds for impact metrics
- Official Lawson's form integration for email capture
- Additional verified locations from Lawson's distribution database
- Written clearance or replacement for third-party assets
- A factual and legal review of campaign copy

### Presentation Mode

For my interview demo, I added a password-protected overlay so I can control when people see the site. When you first visit, you see a Lawson's yellow branded gate with a password field. Enter the right password and you get a little "Welcome" animation before the full experience reveals itself. Once you're in, refreshing doesn't kick you out, it remembers for your session.

The password page also has the interactive sun, something to fidget with while entering the password. It's sized appropriately for each screen size (smaller on phones, bigger on desktops).

And I made sure the overlay actually locks the page properly, you can't scroll or drag behind it to sneak a peek at the content before you're authenticated.

## Disclaimer

This is a demonstration project not operated by or affiliated with Lawson's Finest Liquids. No open source license is granted. See [RIGHTS.md](RIGHTS.md) for the reuse boundary.

---

<p align="center">
  <a href="https://www.buymeacoffee.com/oliverames">
    <img src="https://img.shields.io/badge/Buy_Me_a_Coffee-support-f5a542?style=for-the-badge&logo=buy-me-a-coffee&logoColor=white" alt="Buy Me a Coffee">
  </a>
</p>

<p align="center">
  <sub>
    Built by <a href="https://ames.consulting">Oliver Ames</a> in Vermont
    &bull; <a href="https://github.com/oliverames">GitHub</a>
    &bull; <a href="https://linkedin.com/in/oliverames">LinkedIn</a>
    &bull; <a href="https://bsky.app/profile/oliverames.bsky.social">Bluesky</a>
  </sub>
</p>
