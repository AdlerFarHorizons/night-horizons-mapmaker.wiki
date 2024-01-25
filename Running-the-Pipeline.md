# Docker Notes

[This video describes how to run a PostGIS DB on your computer using docker,
including how to connect QGIS to it.
](https://video.osgeo.org/w/9cZiX3fMCtpPwhZgRw3oqa)

Steps to get a night-horizons-specific instance of PostGIS running on docker.
1. Install docker.
2. Pull the postgis image, `postgis/postgis`. (Optional?)
3. Build the local image, `docker build -t night-horizons .`
4. Run the image, `docker compose up --detach` (detach is optional)
5. Run raster2pgsql, `docker exec postgis-night-horizons-1 raster2pgsql`