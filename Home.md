Welcome to the agglomUA wiki!
## Rationale
During the last steps of urban area delineation, the US Census Bureau splits large "urban agglomerations" based on their delineation in past US Censuses. This obscures urban contiguity.
## Distances used to delineate urban areas
The US Census Bureau defines 3 distances in its delineation process:
* Before urban agglomeration splitting, Extended Block Agglomerations (EBAs) are combined that are separated by 0.25 miles-or-less.
* Before splitting, EBAs may be combined if separated by a "hop" (0.5 miles) or a "jump" (1.5 miles). Hops and jumps are road distances and once a jump has been incorporated, no additional hops are allowed.
## Fully contiguous urban areas
[Example: The Trenton urban area is fully contiguous with both New York--Jersey City--Newark and Philadelphia urban areas](https://github.com/Phylloxera/agglomUA/wiki/Example:-Fully-Contiguous-Urban-Areas)

## Urban areas separated by 0.25 miles or less
Example: The Tampa--St. Petersburg urban area is separated from the Lakeland urban area by 0.2 miles, which is separated from the Winter Haven urban area by 0.1 miles, which is fully contiguous with the Four Corners urban area, which is fully contiguous with the Orlando urban area.

## Urban areas separated by a hop
Example: The San Francisco--Oakland urban area is separated from the Concord--Walnut Creek urban area by 0.32 miles.
## Urban areas separated by a jump
Example: The Philadelphia urban area is separated from the Bel Air--Aberdeen urban area by 0.91 miles, which is separated from the Baltimore urban area by 0.16 miles, which is fully contiguous with the Washington--Arlington urban area (New York City to Washington DC corridor).
## 2020 Urban Agglomerations
[2020 EBA combined urban areas](https://docs.google.com/spreadsheets/d/1kSeI-gexTBjxg2kb0wU_uf3vfuU2vXXzC6w0O8vmdi0/edit?usp=sharing)

Top 10 using only the EBA distance (0.25 miles) for combining:

|NAME|POP|
|----|---|
|New York--Jersey City--Newark, NY--NJ|29625539|
|Los Angeles--Long Beach--Anaheim, CA|15578610|
|Chicago, IL--IN|9253503|
|Washington--Arlington, DC--VA--MD|7730581|
|Boston, MA--NH|7294204|
|Miami--Fort Lauderdale, FL|7262693|
|Dallas--Fort Worth--Arlington, TX|6741427|
|Houston, TX|6489402|
|Tampa--St. Petersburg, FL|5956357|
|San Francisco--Oakland, CA|5353379|

## Gravity Model
An example of gravitational modeling is provided in the demo under the code tab. This analyzes which nearest neighbor urban pairs are likely to agglomerate in the future.