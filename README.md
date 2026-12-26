# Dane County Culinary Atlas

A personal field guide to distinctive dishes, independent kitchens and good meals for the money. Based in Monona, Wisconsin.

<img src="assets/atlas-cover.webp" width="720" alt="Screen-printed illustration of a Wisconsin lake on a dinner plate, surrounded by an arepa, biryani and a pastry">

[Rankings](rankings.md) · [Next outings](wishlist.md) · [On the Horizon](on%20the%20horizon/README.md) · [Cuisine index](cuisines.md) · [Restaurant directory](restaurants.json)

## The rankings

| Leaderboard | Current standing |
| --- | --- |
| **Absolute food quality** | [Swagat — Sun Prairie: 8.8/10](visits/2026-12-25-swagat-sun-prairie.md) (first scored visit). La Taguara is exceptional but still unscored. |
| **Cost-adjusted quality** | [Swagat — Sun Prairie: 8.4/10](visits/2026-12-25-swagat-sun-prairie.md). **La Taguara — East Washington** remains the unscored benchmark to beat. |

[See the prior visits and scoring guide](rankings.md). The rankings are based on firsthand meals. The [wishlist](wishlist.md) tracks unvisited places and their sources.

## Explore from Monona

**Latest visit:** [Swagat in Sun Prairie](visits/2026-12-25-swagat-sun-prairie.md) — 8.8/10 food, 8.4/10 value. See the [wishlist](wishlist.md) for upcoming outings and Swagat revisit ideas.

The directory covers Madison, Monona, Sun Prairie, Middleton, Fitchburg, DeForest, Verona, Waunakee, McFarland and the rest of Dane County. The cuisine index tracks traditions explored and where to look next.

## Record a meal

1. Copy the [visit template](visits/template.md) to `visits/YYYY-MM-DD-restaurant-id.md`. Add a suffix for multiple visits to the same place on the same day.
2. Preserve the original excerpt verbatim, then write a short TLDR and record the actual branch, date, dishes, bill and what the total covers. Use `Unknown` for missing details. Menu prices help plan a visit. The amount paid belongs in the dining record.
3. Match or add the branch in [restaurants.json](restaurants.json), mark it `visited`, and update the [wishlist](wishlist.md), [cuisine index](cuisines.md) and [rankings](rankings.md) as applicable.

## Maintain the atlas

- Every month, check the next outings and reported moves or closures against restaurant sites, branch menus and public listings. Record the date and source links. Verify the next public stop for trucks and pop-ups.
- Look for a few strong additions across underrepresented cuisines or towns each cycle. Consider the cost of a realistic order, the trip from Monona and what distinctive dish makes the stop worth exploring.
- Use stable IDs for dining locations. A `null` location on a visited entry means the branch is unknown. A mobile entry can have a service area and no fixed address.
- Use `planned` for an outing already selected and `candidate` for an option under consideration. Record reported moves, temporary closures and other listing changes with sources. Keep historical dining records tied to where the meals happened.
