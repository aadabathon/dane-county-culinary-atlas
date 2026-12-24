# Dane County Culinary Atlas

A personal dining journal and discovery list for Dane County, based in Monona. Explore distinctive dishes across culinary traditions, with an emphasis on exceptional food, affordability, generous portions and independently owned businesses. **The benchmark to beat is La Taguara on East Washington.**

## Current rankings

| Leaderboard | Starting point |
| --- | --- |
| Absolute food quality | Open pending scored visits. The handoff describes La Taguara as exceptional. |
| Cost-adjusted quality | La Taguara — East Washington is the current personal benchmark. Its meal cost and score are pending a recorded visit. |

The handoff confirms five places visited. See [rankings.md](rankings.md) for the original impressions and what qualifies a visit for each leaderboard.

## Explore

Start with [the wishlist](wishlist.md) for the next outings from Monona. Use [the cuisine index](cuisines.md) for gaps in coverage and [the restaurant database](restaurants.json) for addresses, branch-specific menus and source links.

The area includes Madison, Monona, Sun Prairie, Middleton, Fitchburg, DeForest, Verona, Waunakee, McFarland and the rest of Dane County. The initial sweep includes a candidate or confirmed visit in each named community.

## Record a visit

1. Copy the [visit template](visits/template.md) to `visits/YYYY-MM-DD-restaurant-id.md`. Add a suffix for multiple visits to the same place on the same day.
2. Use the actual branch and date. Record the dishes, total paid, what the total covers and your observations. Enter `Unknown` for missing details. A menu price can help plan a visit, while the amount paid belongs in the dining record.
3. Match or add the branch in [restaurants.json](restaurants.json), mark it `visited`, and update the [wishlist](wishlist.md), [cuisine index](cuisines.md) and [rankings](rankings.md) as applicable.

## Maintain the atlas

- Review the wishlist monthly. Check the next outings and any reported moves or closures against restaurant websites, branch menus and public listings. Record the date and links used. For trucks and pop-ups, verify the next public stop before making a dedicated trip.
- Look for a few strong additions across underrepresented cuisines or towns each cycle. Consider the cost of a realistic order, whether the food merits the trip from Monona and whether a dish offers a new point of comparison.
- Use stable IDs for dining locations. A `null` location on a visited entry means the handoff did not identify the branch. A mobile entry can have a service area and no fixed address.
- Use `planned` for an outing already selected and `candidate` for an option under consideration. Record reported moves, temporary closures or other listing changes in the listing notes with sources. Keep historical visit records tied to where the meals happened.
