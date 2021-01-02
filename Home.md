## Contributions

Any contributions are welcome and greatly appreciated. If you are interested in contributing there are a few guidelines that should be followed for your contribution to be accepted.

1. Please create your own fork from the main branch of this repo and create a feature branch in that fork for any contributions.
2. Submit a pull request of your tested changes to the main branch for integration and provide a detailed description of your change to aid in integration testing.
3. All contributions are to be licensed as GPLv2 or later and marked when possible.

### Contributing System Artwork

Art Book 3:2 has 3 images that are used to display artwork for a given system in EmulationStation
1. [system].svg
   - The logo used to display a systems name
   - Must be an .SVG image
   - All shapes and embedded fonts must be converted to paths
   - Bitmaps are not allowed
   - Color for all paths should be #ffffff
2. [system]-art.png
   - The centered background image displayed on the system view when a user has "Background Art" set to "Centered" under Theme Options
   - Must be a flattened .PNG image (no layers please)
   - Size should be 134w x 480h
   - Please use the mask shape located here to mask your artwork and export the png with background transparency for the area outside of the mask.
   - Keep in mind a system logo will display over the center of your image within a bounding box of 
3. [system]-art-fs.jpg
   - The full screen background image displayed on the system view when a user has "Background Art" set to "Full Screen" under Theme Options
   - Must be a .JPG image
   - Size should be 134w x 480h
   - Please use the mask image supplied in the theme here to mask your artwork to match the rest of the centered backgrounds
   - Also keep in mind a system logo will display over the center of your image within a bounding box of 