# STLandSet (Sichuan-Tibet Land cover Set)

> A remote sensing semantic segmentation dataset for land-cover annotation in the heterogeneous mountainous terrain of the Sichuan-Tibet region.

## Introduction
**STLandSet** provides a regional land-cover semantic segmentation annotation layer over the exact same study area as STRoadSet (centered on Ya'an, Sichuan Province; approx. 102.89° to 103.42° E, 29.83° to 30.17° N). 

Because STLandSet is registered to the exact same base satellite imagery as STRoadSet, the two datasets can be used seamlessly together to analyze operational environments where emergency replanning and terrain analysis are highly needed due to recurrent geological disasters.

## Dataset Features
* **Task Type**: Multi-class semantic segmentation.
* **Base Imagery**: Co-registered to the same base imagery as STRoadSet.
* **Label Source**: Labels are derived from the official GlobeLand30 land-cover product.
* **Dataset Size**: 1,802 image-label pairs after tiling.
* **Image Dimensions**: 256 x 256 pixels.
* **Taxonomy (Classes)**: The label space follows the ten-class GlobeLand30 taxonomy. Seven of those classes are present in the Ya'an study area:
  * Cropland
  * Forest
  * Grassland
  * Wetland
  * Water
  * Artificial surface
  * Bare land

## Download
You can download the full dataset via the link:
https://drive.google.com/file/d/1ZjTg6HPjLFxrBT-zIWuAdZlN38IVV0iw/view?usp=drive_link

## Co-usage with STRoadSet
Since STLandSet and STRoadSet share the same geographic bounding box and base imagery registration, they are highly recommended to be used together. Combining them provides rich multi-label geospatial information, which is particularly useful for terrain cost evaluation, semantic understanding of disaster environments, and post-disaster navigation algorithms.
