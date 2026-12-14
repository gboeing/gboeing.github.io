---
layout: post
title: OSMnx Now Loads PBF Files
date: 2026-12-07 07:00:00-08:00
permalink: /2026/12/osmnx-pbf-released/
---

[OSMnx v2.2.0][1] has been released, including its biggest change in a couple
years: PBF file loading. As many of you have noticed, Overpass servers face
heavy demand, and when they get overwhelmed, queries can time out. By popular
request, OSMnx now lets you skip the server queue by loading a local PBF file
to model your network so you can get on with the analysis. Less waiting for
you and less pressure on the shared infrastructure.

If you are downloading data from the Overpass server, v2.2.0 also introduces
better server error handling to keep backing off and retrying so you can
let it run in the background to complete the job. I hope all this keeps OSMnx
and your analytics workflows sustainable into the future!

![Los Angeles street network visualized with OSMnx, with streets shown in cyan
and magenta on a dark background.][2]

If you haven't used it before, OSMnx is a Python package to easily download,
model, analyze, and visualize street networks and other geospatial features
from OpenStreetMap. You can download and model walking, driving, or biking
networks with a single line of code then analyze and visualize them. You can
just as easily work with urban amenities/points of interest, building
footprints, transit stops, elevation data, street orientations, speed/travel
time, and routing.

For more, check out the OSMnx [documentation][1].

<!-- markdownlint-disable MD013 -->
[1]: https://osmnx.readthedocs.io/
[2]: {{ "/files/img/los-angeles-street-network-osmnx.jpg" | relative_url }}
