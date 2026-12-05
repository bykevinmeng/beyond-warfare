# Beyond Warfare

**Live site:** https://bykevinmeng.github.io/beyond-warfare/

An interactive map for my Beyond Denial final project. It argues that the world should abolish national militaries, keep police and a small, accountable UN peace force (the McCloy-Zorin Joint Statement, UN Doc. A/4879, 1961), and spend the money on people instead.

The world spent $2.89 trillion on militaries in 2025 (SIPRI). The site lets you cut that money in stages and spend it on real, costed goals, like ending hunger, health care, clean water, protecting rainforests and saving the ocean. As you spend, the map turns from red to green and a crowd of people goes from sad to happy.

## How to use it

- **War money cut slider:** cut world military spending from 0 to 95%, through seven stages based on McCloy-Zorin. The stage order and percentages are illustrative, not predictions.
- **Upgrade shop (right):** spend the money you've cut. Click an upgrade again to undo it.
- **Click a country:** see its military spending, share of GDP, spending per person and what its budget alone could pay for.
- **Costa Rica:** the one country that really abolished its army (1948), with its school and social insurance numbers before and after.
- **What if war breaks out?** A hypothetical scene showing how inspectors and the UN peace force would respond.
- **Present:** a guided walkthrough for a class presentation. Use → and ← to move, Esc to exit. After the last slide, → drops you into the full simulation.

## Data

- **Military spending:** SIPRI Military Expenditure Database, 2025 release (v1.2), 161 countries. Countries SIPRI has no figure for show "no data."
- **Upgrade prices:** published estimates from the UN Secretary-General's 2025 report (via UNDP), WHO, the World Bank, UNESCO/UN, the IEA, the ITU, UNAIDS, the Kunming-Montreal Global Biodiversity Framework, the World Resources Institute, Johansen and Vestvik (2020), Sahoo et al. (NBER) and Bregman's *Utopia for Realists*.
- **Costa Rica:** Abarca and Ramírez-Varas, *Journal of Development Studies* (2025), p. 833.

Full MLA citations and notes on how the numbers work are in the Sources section at the bottom of the page. The prices come from different years and methods, and some overlap, so the totals are rough. Which countries turn green and the people on the map are symbolic.

## How it's built

It's one self-contained `index.html` file. D3, TopoJSON, the world map and the data are all inside it, so there's nothing to install and it works offline once loaded. Only the fonts load from Google Fonts.

To update the site, replace `index.html` in this repository. GitHub Pages republishes it in about a minute.

## Credits and terms

- SIPRI data is used under SIPRI's fair-use terms for non-commercial teaching. Credit: Information from the Stockholm International Peace Research Institute (SIPRI) Military Expenditure Database, https://doi.org/10.55163/CQGC9685.
- Map: Natural Earth via world-atlas 2.0.2. Country regions: world-countries 5.1.0. Built with D3 7.9.0 and TopoJSON client 3.1.0.

## AI disclosure

I built this site with help from Claude, an AI model made by Anthropic. I came up with the idea, the argument, what the simulation should show, and every design decision, and I asked for each change. Claude wrote the code, found the military spending data and the upgrade cost estimates, and drafted the on-screen text. Every number on the page comes from a cited source and was checked against it.
