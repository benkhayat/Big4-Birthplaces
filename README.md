# Big4-Birthplaces
A dataset maintained by Ben Khayat containing the birthplaces of all active athletes from the big 4 American sports leagues (NFL, NBA, MLB, and NHL). For an interactive map, visit:

This is a tool I've been wanting for a long time that I've been procrastinating making for myself, but after seeing @coby.covers make a version for a video, I decided it was time for me to get on with it. Many thanks to him for inspiring this project.

The majority of information about players is sourced from ESPN. Birthplaces for all players, as well as college information for the NFL and NBA, are all sourced from there. Information for amateur teams for the NHL and MLB are sourced from their respective league's APIs. The coordinates of each town are sourced from Wikidata.

A couple of notes about this map:
- I tried to specifically pick birthplaces for this map, but many sources conflate birthplaces with hometowns erroneously. If both are available, I deferred to the birthplace. If only their hometown was available, I used that. If neither were available, they were not plotted.

- Since this goes off birthplaces, players may be in unexpected places (e.g. that are different from where they went to high school). The NBA's Cam Thomas, for example, was actually born in Yokosuka, Japan, but was raised entirely in the Hampton Roads area of Virginia. If you can't find a player, search for their name using the bar in the top right.

- Colleges and amateur teams are chosen based on where the player was before they made their first move into their respective league. 

- The map updates when new information about a player's birthplace becomes available, meaning the location for each player on the map is subject to change. I'm maintaining a changelog for when this happens. 

- If you know any of the information on this map to be wrong, please email me with a source showing where their birthplace should be and I'll change it and credit you in the changelog.

- This list is updated on opening night and the last day of the regular season for each respective league. If data for a player who recently debuted is missing, that's why.
