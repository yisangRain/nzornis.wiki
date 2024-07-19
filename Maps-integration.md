# Solution: Niantic [Lightship](https://lightship.dev/)

Niantic's Lightship ARDK is the sole viable solution for live maps integration with the application. The software is fully supported and documented by Niantic and continues to be improved. Other usable features include:


# Research - How to spawn GameObjects based on GPS coordinates

## Niantic VPS and Wayspot
- Excellent tool if the point of interest is a static object
- Uses database and query tools as out-of-box solution from Lightship ARDK

Although VPS and Wayspot are excellent tools to create, upload, and download AR, they are deemed unsuitable for the purpose of NZOrnis.
The VPS assumes that the target objective is a static object i.e. statue or a place, i.e. a building. As NZOrnis is scoped to film wild birds which are not stationary nor persistent, VPS solution cannot be used. 
In relation, to record a particular scan into the Wayspot which is managed by Niantic, the scan must be approved by Niantic. 
Private scans may differ, yet still relies on scanning surroundings to match with the database.

As for the purpose of NZOrnis which only requires GPS coordinate to place and query user-uploaded items, the full VPS and Waysport integration will not be used.

## Relational database, grid-mapping, and nearest-neighbour algorithm
- Split the GPS coordinates of New Zealand into square grids
- place each user-uploaded item into the respective DB table that corresponds to the grid cell, based on the coordinates
- Use nearest neighbour algorithm to scan the entries within the table
- Spawn the result onto the map as interactable objects on the user's application
 

# Research - How to integrate Maps

## Bing Maps / [Microsoft Garage Maps](https://www.microsoft.com/en-us/garage/profiles/maps-sdk/)

- Small, satellite image-based maps.
- Full integration with Unity.

However, support for the SDK will be terminated in the 3rd quarter of 2024, making it unsuitable for the project.

## [MapBox Unity SDK](https://www.mapbox.com/unity)

- MapBox's own Unity package supports full editor UI integration.

This is a dead project. According to forum posts, the outdated package does not work with the latest Android versions and could not be installed within Unity 2022.3.26.

## OpenStreetMap

- Creation from scratch.

Perhaps the most novel approach, but building a maps and Unity integration from scratch requires greater resources (primarily development time) than what is currently available.