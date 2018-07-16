## **About Contract Offering Distribution**

In order to have a more realistic contract offering we made a research on the types os satellies launched from 2015 to mid 2018. Since miniturized satellites outnumber all other types, the research was also made in a per launch basis (which is the one used).

|Sat type|2015|2016|2017|2018|%|
|---|---|---|---|---|---|
|Generic|4|3|9|6|2%|
|Spy|20|14|19|16|7%|
|Weather|2|5|3|3|1%|
|Communication|32|23|30|14|10%|
|Survey|4|5|2|3|1%|
|Observation|4|10|13|16|5%|
|Navigational|14|12|7|7|4%|
|Science|6|8|1|1|2%|
|Miniaturized|154|116|317|40|66%|
|Totals|245|196|401|107|949|

|Sat launch|2015|2016|2017|2018|%|
|---|---|---|---|---|---|
|Generic|4|3|7|4|6%|
|Spy|17|15|15|11|18%|
|Weather|2|5|3|3|4%|
|Communication|25|16|25|10|24%|
|Survey|4|5|2|2|4%|
|Observation|7|9|11|11|12%|
|Navigational|10|8|6|4|9%|
|Science|3|7|1|2|4%|
|Miniaturized|16|18|16|15|20%|
|Totals|88|86|86|62|322|

>Notes:

>Since Iridium is a very big communication constellation it was no included

>Different types of satellites launched together account for 1 launch for each type

>Same type of satellitess launched together account for 1 launch for that type

>Some sats missions were guessed due to lack of information

>Every payload that did not fit the categories nor was ISS related was considered generic

>The line between Earth survey sat and science sat is not clear, so they will share the %

>Miniaturized sats were not attributed function

>All military satellites were considered spy

***

## **About Satellites Masses**

Some contracts required the satellite to have a certain mass
* Miniaturized satellites will have a maximum mass, so they fit as a secondary payload
* Communication and Weather satellites are huge, so to increase difficulty a mass range of several tons was set
* Other types of satellites have a very large mass variation, so no mass parameter was set

The full data gathered is available here: https://docs.google.com/spreadsheets/d/1XRGifqqYmGQRtU74I6vaVLN4eb83I8Nm68gtM_NMeT8/edit#gid=0

For miniaturized stock satellites to be viable another study was done, taking into account the probe core masses, if the needed a reaction wheel (if so, its mass was added to the probe core mass), solar panels, batteries and antenna masses were also taken into account.
The lightest viable satellite has a mass of 125kg and it's made of:
* 1 x Probodobodyne OKTO2 (40kg)
* 1 x Small Inline Reaction Wheel (50kg)
* 4 x OX-STAT Photovoltaic Panels solar (20kg)
* 2 x Z-100 (or 1 x Z-200) Rechargeable Battery Pack (10kg)
* 1 x Communotron-16 (5kg)
So to give some room, a maximum mass of 250kg was established

For communication was stablished a range between 2000 and 4000kg and for weather, since they are a little lighter, between 1750 and 2000kg

>Notes:

>The masses provided in the Google Sheet are only samples to get a general idea

>The masses provided in the Google Sheet for spy satellites are estimated since they are confidential

***

## **About Orbits**

The orbits for each type of satellite take into account real life applications or hisrorical reasons.
* For spy satellites contracts
   * Spy satellites during cold war used a Molniya orbit, with is a high eccentric high inclination orbit with a period of 12h. The reason for this is to spend a good amount of time above a place with higher latitude (USA/USSR) to collect data and then, 12h later, the the same in the oppossite hemisphere (USSR/USA)to send the data collect.
   * A lot of military satellites nowadays are in stationary orbit or secret orbits (until found by amateurs astronomers).
   * For these reasons, this to orbits where choosen for spy satellites contracts, with the stationary being more common than Molniya.

* For communication satellites contracts
   * Most are in stationary orbit so they can cover a specific region of the globe.
   * Due to the necessity of covering high latitude regions a tundra orbit is used. It's a synchronous orbit with a high inclination and high eccentricity so the satellite describes a figure eight in the sky, stay most of the time above a specific region.
   * Almost all of these contracts will ask for a stationary orbit, but seldomly will ask for a tundra.

* For weather satellites contracts
   * For the same reason as communication satellites, weather (meteorological) satellites are in stationary orbit, so the can observe the weather above a specific region.
   * Polar orbits are also used when coverage of the whole body is wanted. Polar orbits are generally much lower and sun synchronous.
   * Most of theses contracts will be offered to stationary orbit, but some will be to polar.

* For survey satellites contracts
   * Survey satellites are the ones the study the body for research pupouses (geology, magnetic field, atmosphere, climate, forest monitoring...).
   * Since they can have very objectives, their orbit could vary a lot as well and none specific orbit can be set for them.
   * So, for gameplay reasons, these satellites will mostly be in a medium or high orbit with different levels on inclination and eccentricity.

* For observation satellites contracts
   * These are satellites that the main role is image the body (mapping, monitoring, study, commercial services...).
   * Most of these are in low polar orbit to obtain higher resolution and whole body coverage but some may be found in other altitudes and inclinations as well.
   * Also for gameplay reasons, most of theses contracts are for low polar orbits, but some are for other inclinations and altitudes (up to medium orbits).

* For science and miniaturized satellites contracts
   * Science (research) satellites objectives are diverse, so are their orbits. Miniturized satellites sometime have their orbits bound to a similar orbit of the main payload of the launch, so they don't have much say in it.
   * These leads to these satellites' contracts to not ask for as specific orbit, only to ask to be in orbit. The player is free to use this satellites to accomplish other objectives that they might have
   * Science contracts specifically will also ask for fly-bying (?) or landing.

* For generic satellites contracts
   * Generic satellites are generic. The save no specific purpouse and can do everything or nothing. Their RL counter parts are satellites that are thechnology demonstrators or ones that don't fall easily in any of the above categories.
   * Since they don't have poupouse, they orbit aren't specified and contracts will ask for all altitudes and inclination. Care was taken so that their orbits are within Kerbin's SOI and don't enter Mun's or Minmus' SOI (modded compatibility for this won't probably exist).

***

## **About Navigational Satellites Constellations**

Some RL Satellite Navigational Systems are being studied to be implemented. They are GPS, Galileo, GLONASS, IRNSS and QZSS. GPS and QZSS are certain to enter this pack, since their are unique, GLONASS and Galileo are much a like, so maybe only one enters the pack.
* GPS constellation uses 6 orbital planes with a semi-synchronous, circular orbit inclined 55°. Each orbital plane is equally spaced and populated with 4 satellites.
* IRNSS constellation is made of 3 satellites in starionary orbit with 50° of separation and 4 satellites in synchronous orbit inclined 29° (2 pairs sapareted by 55°, the satellites of each pair are 180° out of phase).
* QZSS constellation uses 4 (7 in the future) tundra orbits equally spaced, each with one satellite. This provides only local coverage.
* Galileo and GLONASS both uses 3 orbital planes with circular orbits and equally spaced, but Galileo's orbits are higher (a bit higher the semi-synchronous), inclined 56° and populated with 9 satellites, and GLONASS' orbits are lower (a bit lower the semi-synchronous), inclined 64,8° and populated with 8 satellites. Due to being very similar, their difference with previous ones would dictate their "acceptance".

The constallations would be scaled down (if possible) in order to not be too much demanding and match the game spirit. GPS would have 2 or 3 satellites per orbital plane, GLONASS/Galileo 4 or 5. IRNSS would probably have 2 stationary and only 1 pair of synchronous and QZSS woudl have 3 satellites.

The idea is to have one contract for each orbital plane, so multiple satellites would be launched together. Is up to the player to put the in their correct separation (probably the contract won't ask for this).

**_Is also recommended to save your game before launching. If you fail, you could be left in a situation where you can't revert your flight and the contract will be impossible to complete._**


***

## **About Interplanetary Missions**

Some satellites purpouse are bound to the kerbal kommunity as Wheater, Spy, Observation and Navigational. There's nothing to be spied on somewhere else, there nothing to use a navigational network either.

The Survey and Science will also do the role of both Observation and Wheater. Communication satellites will provide a link to the home world for surface missions and orbiters. Miniaturized satellites can be sent to other bodies as showed be RL MarCO mission, but it will be very rare.