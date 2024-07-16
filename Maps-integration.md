# Solution: Niantic [Lightship](https://lightship.dev/)

Niantic's Lightship ARDK is the sole viable solution for live maps integration with the application. The software is fully supported and documented by Niantic and continues to be improved. Other usable features include:

- [VPS](https://lightship.dev/products/vps): Fixing AR objects based on the device GPS, avoiding drifting.
- Wayspots: Saving and sharing objects based on the GPS anchor.

# Research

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