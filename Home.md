# Just briefly want to explain here which direction this Repository is planned to go:

## WallpaperCrawler:
-Should return dimensions of each particular wallpaper
-Should return a HashValue for Deduplication (possibly deduplication already happens internally)
-Should optionally use some FaceRecognition to deliver matching Names on persons in the wallpaper
   (currently planned via Azure FaceApi)

## PersonCrawler:
-Should gather information about People from various websites (similar to WallpaperCrawling)

## FaceApi: (will be in a seperate project)
-Should deliver some ways to be trained, mapping persons to names.

## Filter:
-Should provide some multilayer filter to filter Wallpapers down to Categorys, Ratios, possibly Persons etc.

## Downloader:
-Should provide functionality to download wanted Wallpapers using above Filtering option.

## WallpaperSetter:
-Should provide functionallity to set individual Wallpapers on available screens
   (this sounds quite easy, but currently only planned for Win10 / Win7 does have some weird behaviour with coordinate system)

