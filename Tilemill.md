This tutorial describes how to use data served by clld apps (like [APiCS](http://apics-online.info)) with [tilemill](https://www.mapbox.com/tilemill/) version 0.10.

As explained in the [tilemill docs](https://www.mapbox.com/tilemill/docs/manual/adding-layers/), data can be imported in the GeoJSON format from a public HTTP URL. clld apps provide exactly such URLs, e.g. to get the GeoJSON data of an APiCS feature simply append '.geojson' to the URL in your browser's location bar when looking at a feature: <http://apics-online.info/parameters/3.geojson>. Now tilemill doesn't recognize nested structures in the GeoJSON 'properties' fields, therefore clld apps provide another variant of GeoJSON data with flattened properties to use with tilemill. Again, this data is just one URL away: <http://apics-online.info/parameters/3.flat.geojson>.

To jumpstart a tilemill 0.10 project (i.e. to create a project directory as described [here](https://www.mapbox.com/tilemill/docs/manual/files-directories/)) based on the data of a parameter of a clld app, you can run
[a python 2.7 script](https://github.com/clld/clld/blob/master/clld/scripts/tilemill.py). This script will create a zip-file which can be unzipped into the [project directory of your tilemill installation](https://www.mapbox.com/tilemill/docs/manual/files-directories/#directory_overview).

For example running

    python tilemill.py http://apics-online.info/parameters/6

will create the file apics-online-info-6.zip


## Examples

### Combining data from WALS and WOLD

We may be interested in comparing lexical data from the [the World Loanword Database](http://wold.livingsources.org) with a [WALS](http://wals.info) feature.

To do so, we can create three layers, two with data from WOLD using http://wold.livingsources.org/meaning/4-31.flat.geojson and http://wold.livingsources.org/meaning/4-33.flat.geojson as datasources, and one with data from WALS using http://wals.info/feature/129A.flat.geojson as datasource.

To compare the data, we can display the words for the meaning "the hand" and for the meaning "the arm" and colored dots for the values of the feature "Hand and Arm":

    #wold-hand {
      text-wrap-width: 200;
      text-allow-overlap: true;
      text-face-name: "DejaVu Sans Bold";
      text-name: [values_0_name];
      text-vertical-alignment: top;
      text-dy: -2;
    }

    #wold-arm {
      text-wrap-width: 200;
      text-allow-overlap: true;
      text-face-name: "DejaVu Sans Bold";
      text-name: [values_0_name];
      text-vertical-alignment: bottom;
      text-dy: 2;
    }

    #wals-hand-and-arm {
      [values_0_domainelement_name="Different"] {
    	marker-fill: green;
      }
      [values_0_domainelement_name="Identical"] {
  	marker-fill: red;
      }
    }
