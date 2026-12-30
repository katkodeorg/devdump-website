# Geospatial indexing and geo filters

How to answer 'everything within 500 m' and 'the 5 nearest' fast: great-circle distance, SRIDs, geohash, S2 and H3 cells, R-trees and how they are built, KNN, polygons and joins, with two labs.

Applied AI · Core · 11 lessons · about 165 minutes · https://devdump.katkode.com/courses/geospatial-indexing

## What you will learn

- Compute great-circle distance and a safe lat/lon bounding box, and explain why degree math fails near the poles and the antimeridian.
- Pick an SRID and choose between geometry and geography, and explain why Web Mercator distances are wrong by 1/cos(latitude).
- Encode a geohash, compute its 8 neighbors, and run a radius query as a cell covering plus an exact distance filter.
- Choose a cell precision or covering size for a radius and latitude, and estimate the false positives it fetches.
- Compare geohash, S2, H3, R-tree (PostGIS GiST) and Lucene BKD indexes and pick one for a workload.
- Trace R-tree insertion with a quadratic split, and explain why R*-tree rules and STR bulk loading give better trees.
- Answer k-nearest-neighbor queries with ring expansion and a stopping rule, or best-first search on a tree.
- Test point-in-polygon by ray casting, and speed up geofences and spatial joins with box indexes and interior cells.

## Lesson 1: Distance on a sphere, and why degree boxes break

A sensor map, a ride app and a store locator all ask the same question: *which rows are within r meters of this point?* With a million rows, computing the distance to every row on every query is too slow. A **geospatial index** lets the database look at only the rows that could be close.

Before indexing anything, we need to measure distance correctly, because the Earth is not flat and latitude and longitude are angles, not meters.

**Latitude** ($\varphi$, the Greek letter phi) is the angle north or south of the equator, from -90 to 90 degrees. **Longitude** ($\lambda$, the Greek letter lambda) is the angle east or west of the prime meridian, from -180 to 180 degrees. A meridian is a half circle of constant longitude running from pole to pole; the prime meridian, longitude 0, passes through Greenwich in London.

On a sphere of mean radius 6,371 km, one degree of latitude is always about 111.19 km. That number comes from walking along a meridian, which is part of a circle of radius 6,371 km: the full circle is 2 pi times 6,371, about 40,030 km, and 40,030 km divided by 360 degrees is 111.19 km. One degree of longitude is that much only at the equator. Walking east at latitude phi, you go around a smaller circle, the circle of latitude, whose radius is its distance from the Earth's axis, $R\cos\varphi$. So a degree of longitude is 111.19 km times $\cos\varphi$: it shrinks with $\cos\varphi$ and reaches zero at the poles, where all meridians meet.

The shortest path between two points on a sphere runs along a **great circle**: a circle whose center is the center of the Earth, like the equator or any meridian. The length of that path is the **great-circle distance**. It equals the Earth's radius times the angle between the two points as seen from the Earth's center, measured in radians. Flat formulas on degrees miss it because they ignore that the east-west scale changes with latitude.

**Predict:** The Louvre is at (48.861111, 2.336389) and the Musée d'Orsay at (48.86, 2.327). Treat degrees as flat x and y, take the straight-line distance in degrees and multiply by 111.19 km. Is the answer about right, too small, or too large?

*Answer:* **Too large, by half.** The gaps are 0.0011 degrees north and 0.0094 degrees east, so the flat distance is 0.0095 degrees, and 0.0095 x 111.19 km gives 1,051 m. The true great-circle distance is 698 m. At latitude 48.86, a degree of longitude is only the cosine of 48.86 degrees, about 0.66, times as long as a degree of latitude, and most of this separation is east to west. (Both coordinate pairs come from examples in the docs of Elasticsearch, a search engine we meet at the end of this lesson.)

To get that central angle from coordinates, the standard tool is the **haversine**, short for half versed sine. The versed sine of an angle theta is 1 minus cos theta, so the haversine is (1 minus cos theta) / 2, which equals sin squared of theta over 2. The formula below adds the haversine of the latitude gap to the haversine of the longitude gap, scaled by cos phi1 times cos phi2 because east-west gaps shrink with latitude. That sum, a, is the haversine of the central angle, so the angle is 2 times the arcsine of the square root of a, and the distance is R times that angle.

Why not the simpler spherical law of cosines? For nearby points it takes the arccosine of a number extremely close to 1, and floating-point rounding eats the answer. Working with sin squared of half-angles keeps tiny distances accurate.

$$
a = \sin^2\!\left(\frac{\Delta\varphi}{2}\right) + \cos\varphi_1 \cos\varphi_2 \sin^2\!\left(\frac{\Delta\lambda}{2}\right), \qquad d = 2R\,\operatorname{atan2}\!\left(\sqrt{a}, \sqrt{1-a}\right)
$$
*The haversine formula. In words: a is the haversine of the latitude gap plus cos phi1 times cos phi2 times the haversine of the longitude gap; d is 2R times the angle whose sine is the square root of a. Angles in radians, R = 6,371 km. It stays numerically well-conditioned even for tiny distances.*

```
function haversineMeters(lat1, lon1, lat2, lon2) {
  const R = 6371000; // mean Earth radius in meters
  const rad = (d) => (d * Math.PI) / 180;
  const dPhi = rad(lat2 - lat1);
  const dLam = rad(lon2 - lon1);
  const a = Math.sin(dPhi / 2) ** 2 +
    Math.cos(rad(lat1)) * Math.cos(rad(lat2)) * Math.sin(dLam / 2) ** 2;
  return 2 * R * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
}

haversineMeters(48.861111, 2.336389, 48.86, 2.327); // 697.9 (Louvre to Orsay)
haversineMeters(0, 179.9, 0, -179.9);               // 22239 (across the antimeridian)
```
*Haversine in JavaScript. The numbers in the comments were computed with this exact function.*

**Animation: How long is one degree of longitude?**
1. The flat-map assumption: every degree is about 111.19 km, in any direction, at any latitude.
2. The real length of one degree of longitude on a sphere (computed with haversine). At 60 degrees it is already half; a degree of latitude stays 111.19 km everywhere.
3. Near the poles a 'square' lat/lon box becomes a thin sliver: at 80 degrees it is almost 6 times taller than wide, at 89 degrees about 57 times.

Two places where degree arithmetic breaks outright:

- **The antimeridian** (longitude 180). Points at (0, 179.9) and (0, -179.9) are 22.24 km apart, yet their longitudes differ by 359.8 degrees. A box filter written as `lon BETWEEN 179.8 AND -179.8` matches nothing, because the minimum is larger than the maximum. A box that crosses 180 must be split into two boxes.
- **The poles.** At latitude 89.9, points at longitude 0 and longitude 180 are also 22.24 km apart, across the pole. A circle that contains a pole contains every longitude, so its bounding box (the smallest latitude and longitude ranges that contain it) is a full band, not a small box.

**The bounding box of a radius query.** The cheapest first filter is a box in degrees that is sure to contain the circle. Latitude is easy: meridians are great circles, so a circle of radius r reaches r/R radians north and south. For 500 m at the Louvre that is 0.004497 degrees: latitudes 48.856614 to 48.865608.

Longitude is subtler. The circle's easternmost point is not due east of the center but a little closer to the pole, where meridians converge. Jan Matuschek's [derivation](http://janmatuschek.de/LatitudeLongitudeBoundingCoordinates) gives the half-width below; for 500 m at the Louvre it is 0.006835 degrees, so longitudes 2.329554 to 2.343224.

$$
\Delta\varphi = \frac{r}{R}, \qquad \Delta\lambda = \arcsin\!\left(\frac{\sin(r/R)}{\cos\varphi}\right)
$$
*Half-height and half-width of the box, in radians. The shortcut r/(R cos phi) walks along the circle of latitude instead and is too narrow: in Matuschek's 1,000 km example at about 80 degrees north it gives 0.90 rad where the correct value is 1.12 rad.*

The two failures from above become two rules. If the latitude plus r/R passes 90 degrees (or minus r/R passes -90), the pole is inside the circle, so the box spans all longitudes. If the longitude range leaves -180 to 180, split it into two boxes, one each side of the antimeridian.

Rows inside the box are only candidates: the box is about 2r by 2r on the ground and the circle fills $\pi/4$ of it, so with evenly spread points about 21% of candidates are false positives. The labs in lessons 10 and 11 measure exactly that. PostGIS `ST_DWithin` and Elasticsearch (both introduced just below) use the same idea: a cheap box test first, the exact distance second.

> **warn:** Misconception: latitude and longitude are x and y on a flat grid. They are angles on a sphere. Any shortcut that treats them as planar (Euclidean distance on degrees, fixed-size degree boxes) is wrong by a factor of $1/\cos\varphi$ in the east-west direction and breaks at 180 degrees longitude and near the poles.

The sphere is itself a model. The Earth is slightly flattened: its equatorial radius is 6,378.1 km and its polar radius 6,356.8 km, about 21 km or 0.3 percent shorter. So mapping tools can also measure on a **spheroid**, an ellipsoid of revolution (a sphere squashed at the poles), such as the WGS 84 model that GPS uses.

Two tools appear throughout this course. **PostGIS** is the extension that adds spatial types, functions and indexes to the PostgreSQL database; its `geography` type stores longitude and latitude and measures in meters. **Elasticsearch** is a search engine built on the Lucene library; it calls the great-circle calculation arc and a faster flat approximation plane.

> **key:** Use great-circle distance for the final answer, and the spheroid when errors of typically 0.3% (at most about 0.5%) matter. That is why PostGIS `geography` defaults to `use_spheroid = true`, and Elasticsearch `geo_distance` defaults to `distance_type: arc` (the faster `plane` is documented as inaccurate over long distances and near the poles).

**Quiz:** A service filters sensors with a box of plus or minus 0.01 degrees in both latitude and longitude around a point at latitude 60 N. What area does that box cover on the ground?
A. About 2.2 km by 2.2 km, a square
B. About 2.2 km north to south but only about 1.1 km east to west
C. About 1.1 km by 1.1 km, a square
D. About 1.1 km north to south and 2.2 km east to west

*Answer:* B. About 2.2 km north to south but only about 1.1 km east to west. 0.02 degrees of latitude is 0.02 x 111.19 = 2.22 km anywhere. 0.02 degrees of longitude at 60 N is 0.02 x 55.6 = 1.11 km, because longitude degrees shrink with cos(60) = 0.5. A radius filter built this way silently drops matches to the east and west.

**Quiz:** A ship-tracking query in Fiji uses the filter lon ≥ 179.5 AND lon ≤ -179.5 to find ships within about 50 km of the antimeridian. It returns zero rows even though ships are there. What is the fix?
A. Swap the bounds to lon ≥ -179.5 AND lon ≤ 179.5
B. Convert longitudes to radians before comparing
C. Split the box into two: lon ≥ 179.5 OR lon ≤ -179.5
D. Use a larger box so the bounds no longer cross 180

*Answer:* C. Split the box into two: lon ≥ 179.5 OR lon ≤ -179.5. The interval wraps around 180, so no single number is both at least 179.5 and at most -179.5. The correct region is the union of two ranges. Swapping the bounds selects almost the whole planet instead, and a larger box still wraps.

**Quiz:** A service builds the box for a 1,000 km radius around a point at 80 degrees north using longitude plus or minus r/(R cos phi). What happens?
A. Nothing: at that size the box is far too wide, so it only costs extra candidates
B. The box crosses the pole, so it must be split at 180 degrees
C. Latitude is wrong, because meridians shrink near the pole
D. The box is too narrow in longitude, so real matches near its east and west edges are silently dropped

*Answer:* D. The box is too narrow in longitude, so real matches near its east and west edges are silently dropped. The circle's widest longitude lies poleward of its center, so walking along the circle of latitude underestimates it (0.90 rad instead of 1.12 rad in Matuschek's example). Too narrow a filter loses rows; the arcsin formula is the safe one. The latitude bound r/R is exact, and the pole case applies only if the latitude plus r/R passes 90.

## Lesson 2: Projections, SRIDs, and geometry versus geography

The pair (2.336389, 48.861111) could be the Louvre in degrees, or a point 2 m east and 49 m north of some origin in meters. Numbers alone do not say. The PostGIS workshop puts it this way: a coordinate and an SRID together define a location; without an SRID, a coordinate is just an abstract notion.

An **SRID** (spatial reference identifier) is an integer naming a coordinate reference system: the datum (which model of the Earth), the units, and, for flat maps, the projection. Most codes come from the EPSG registry (begun in 1985 at the oil company Elf and kept by the European Petroleum Survey Group, hence the name), and PostGIS stores each definition in its `spatial_ref_sys` table.

Three systems cover most real work:

- **EPSG:4326**: longitude and latitude in degrees on the WGS 84 spheroid, the system GPS reports. PostGIS writes it longitude first.
- **EPSG:3857**: Web Mercator, the projection web maps draw tiles in. Its units are called meters, and it covers only latitudes between 85.06 south and 85.06 north.
- **UTM zones**: 60 strips, each 6 degrees of longitude wide, each with its own transverse Mercator projection in meters. Paris is in zone 31 (0 to 6 degrees east), [EPSG:32631](https://epsg.io/32631); the workshop's New York data uses zone 18, EPSG:26918.

A **projection** is a rule that flattens the curved surface onto a plane. No flat map keeps every distance, so each projection chooses what to distort.

**Predict:** In PostGIS, `ST_Distance` between Los Angeles airport and Paris CDG, both stored as `geometry` with SRID 4326, returns 121.898. What unit is that, and is it useful?

*Answer:* **Degrees, and it is meaningless.** `geometry` does flat (Cartesian) math in the units of its SRID, and 4326 is in degrees. The same two points cast to `geography` return 9,124,665 m, the distance on the spheroid; both numbers are from the PostGIS workshop. Our spherical haversine from lesson 1 gives 9,103 km, 0.24% shorter, which is the size of error a sphere model makes.

Why can't Web Mercator measure? The Mercator projection wraps a cylinder around the equator. A circle of latitude has radius $R\cos\varphi$ but is drawn as wide as the equator, so east-west distances are stretched by $1/\cos\varphi$, the same factor as in lesson 1. The projection is **conformal** (it keeps small shapes and angles), so north-south distances are stretched by the same factor, and areas by its square.

At 60 degrees, lengths look 2 times and areas 4 times too large. At the Louvre (48.86 degrees) the factor is 1.52: the 698 m walk to Orsay reads 1,062 m in EPSG:3857.

**Animation: Web Mercator scale factor by latitude**
1. Lengths in EPSG:3857 grow as 1/cos(latitude). At the equator the map is true to scale; at 60 degrees every length is drawn twice as long.
2. Because the projection is conformal, north-south lengths stretch by the same factor, so areas grow by its square: 4 times at 60 degrees, 33 times at 80.
3. At the Louvre, 48.86 degrees, lengths are 1.52 times too long and areas 2.31 times. A 500 m buffer drawn in 3857 there is really about 329 m on the ground.

```
import math
R, A = 6371000, 6378137        # mean radius; Web Mercator sphere radius
louvre, orsay = (48.861111, 2.336389), (48.86, 2.327)   # (lat, lon)

def haversine(p, q):
    f1, f2 = math.radians(p[0]), math.radians(q[0])
    dl = math.radians(q[1] - p[1])
    a = (math.sin((f2 - f1) / 2) ** 2
         + math.cos(f1) * math.cos(f2) * math.sin(dl / 2) ** 2)
    return 2 * R * math.asin(math.sqrt(a))

def web_mercator(p):           # EPSG:3857 x, y
    lat, lon = map(math.radians, p)
    return A * lon, A * math.log(math.tan(math.pi / 4 + lat / 2))

(x1, y1), (x2, y2) = web_mercator(louvre), web_mercator(orsay)
print(f"4326 geometry: {math.dist(louvre, orsay):.6f} degrees")
print(f"great circle:  {haversine(louvre, orsay):.1f} m")
print(f"3857 planar:   {math.hypot(x1 - x2, y1 - y2):.1f} m")
# UTM zone 31N: central meridian 3 E, k0 = 0.9996 (spherical formula)
phi, dlam = math.radians(louvre[0]), math.radians(louvre[1] - 3)
k = 0.9996 / math.sqrt(1 - math.sin(dlam) ** 2 * math.cos(phi) ** 2)
print(f"UTM 31N scale: {k:.6f}, so 697.9 m reads {697.9 * k:.1f} m")
```
*Louvre to Orsay in three systems (Python, run as shown; output: 0.009455 degrees, 697.9 m, 1062.0 m, and a UTM scale of 0.999629 so the 697.9 m reads 697.6 m). The UTM line uses the spherical transverse Mercator scale formula, a close approximation of the real ellipsoidal one.*

**UTM** turns the cylinder sideways so it touches the Earth along one meridian, the zone's central meridian (3 degrees east for zone 31), and shrinks scale there to 0.9996. The point scale is $k = k_0/\sqrt{1-\sin^2\Delta\lambda\,\cos^2\varphi}$, with $\Delta\lambda$ the longitude from the central meridian, so it rises from 0.9996 on that meridian to about 1.001 at the zone's edge on the equator. Within a zone, linear distortion stays around 1 part in 1,000: at the Louvre, 0.04% short. That is why a local projected system is the right place for heavy planar math such as buffers, areas and distance-based interpolation (the spatial-interpolation course, a natural next step, builds on this).

> **warn:** Never measure in EPSG:3857: it is a drawing system, wrong by 1/cos(latitude). And do not `ST_Transform` inside a `WHERE` clause: the PostGIS workshop notes that spatial indexes are built in the stored SRID, so comparing in another SRID often skips the index. Pick one SRID per database and transform only at the edges.

A rule of thumb, following the PostGIS workshop's conclusion:

- **Data spread over a continent or the world, distances in meters:** `geography` (lon/lat, SRID 4326). It handles the poles and the antimeridian, and its index does too, but it has fewer functions and costlier math: haversine needs two square roots, an arctangent, four sines and two cosines where Pythagoras needs one square root.
- **Data inside one city or region, heavy computation:** `geometry` in a local projected system (a UTM zone or a national grid), where units are meters and distortion is tiny.
- **Drawing tiles:** EPSG:3857, and nothing else.

Mixing SRIDs in one call is an error in PostGIS (`Operation on mixed SRID geometries`), which is a feature: it stops silent nonsense.

> **key:** A coordinate means nothing without its reference system. `geometry` measures in the units of its SRID (degrees for 4326), `geography` measures in meters on the spheroid, and a projected system is only accurate near where it was designed for.

**Quiz:** A table stores sensor locations as `geometry(Point, 4326)`. The query `ST_DWithin(geom, ST_SetSRID(ST_MakePoint(2.34, 48.86), 4326), 500)` returns every sensor in Europe. Why?
A. The GiST index is stale and returns too many rows
B. ST_DWithin ignores the radius on points
C. The radius is read in the SRID's units, so 500 means 500 degrees, which covers everything
D. Longitude and latitude are swapped in ST_MakePoint

*Answer:* C. The radius is read in the SRID's units, so 500 means 500 degrees, which covers everything. geometry math uses the SRID's units, and 4326 is in degrees, so 500 is far larger than the planet. Cast to geography (then 500 means meters) or store in a projected SRID. ST_MakePoint does take longitude first, so the order here is right.

**Quiz:** A region is shaded on a Web Mercator map at 60 degrees north and looks the same size as a region at the equator. How do their true areas compare?
A. The northern region is really about 4 times smaller
B. They are equal, because Mercator preserves area
C. The northern region is really 2 times smaller
D. The northern region is really 4 times larger

*Answer:* A. The northern region is really about 4 times smaller. Mercator stretches both directions by 1/cos(60) = 2, so areas by 4: the same drawn area covers a quarter as much ground. Mercator preserves shapes (it is conformal), not areas; 2 is the length factor.

## Lesson 3: Geohash: interleave the bits, name the cell

Ordinary database indexes (B-trees, sorted files) are one-dimensional: they are fast at 'all keys between A and B'. A location has two coordinates. The trick behind geohash is to turn the 2D point into a single sortable key, so that the key names a **cell**, a small region of the map, and points in the same cell share a key prefix.

The key comes from a **Z-order curve**, also called **Morton order** after Morton's 1966 IBM report on geodetic databases. A curve here means a path that visits every cell of a grid exactly once; a cell's position along the path becomes its one-dimensional key, and this path is named for the Z shape it traces in each square of four cells. To build it, write the x and y cell numbers in binary and **interleave** their bits: x bit, y bit, x bit, y bit. Each pair of bits picks one quadrant of the current square, so the code is a path down a tree of quadrants, a **quadtree** (each node splits into 4 children). Gustavo Niemeyer published **geohash** in 2008, applying the same idea to longitude and latitude and writing the bits in base 32: one character per 5 bits, since 2 to the power 5 is 32.

**Animation: Morton (Z-order) codes on a 4 x 4 grid**
1. Each cell's code interleaves the 2 bits of x with the 2 bits of y, x first. Cell (x=1, y=1) has x=01 and y=01, interleaved 0011 = 3.
2. Codes 0 to 3 all start with bits 00: they fill the bottom-left quadrant. A shared prefix means the same parent cell, which is why a prefix query finds a whole region.
3. Codes 4 to 7 fill the next quadrant up. The curve traces a Z (or N) shape in each quadrant, then jumps to the next quadrant.
4. The catch: cells 3 and 9 touch, yet their codes share no prefix and 5 other cells sit between them in the order. Close codes imply close cells; close cells do not imply close codes.

The geohash encoding, precisely:

1. Start with the longitude range [-180, 180] and the latitude range [-90, 90].
2. Take the midpoint of the longitude range. Emit 1 and keep the upper half if the point is at or above it; otherwise emit 0 and keep the lower half.
3. Do the same for latitude, then alternate: longitude, latitude, longitude, and so on.
4. Group the bits in fives and map each group (0 to 31) to the alphabet `0123456789bcdefghjkmnpqrstuvwxyz` (all digits and lowercase letters except a, i, l and o).

**Animation: Encoding the Louvre (48.861111, 2.336389) to 4 characters**
1. Longitude 2.336389: at or above midpoint 0, so 1. Below 90, 45, 22.5 and 11.25, so 0, 0, 0, 0. Ten halvings leave the range [2.109375, 2.4609375].
2. Latitude 48.861111: above 0 (1), above 45 (1), below 67.5 (0), below 56.25 (0), below 50.625 (0), and so on. Ten halvings leave [48.69140625, 48.8671875].
3. Interleave, longitude first: lon1, lat1, lon2, lat2, and so on. The 20 bits describe a cell of 0.3515625 degrees of longitude by 0.17578125 degrees of latitude.
4. Group into fives: 11010 = 26 = u, 00000 = 0 = 0, 01001 = 9 = 9, 11001 = 25 = t. The geohash is u09t. Each extra character appends 5 more bits and shrinks the cell.

**Animation: Louvre vs Orsay (698 m apart), bits 21 to 30**
1. Both museums encode to u09t for the first 20 bits. Here are the next 10 bits (characters 5 and 6) for each.
2. The first difference is bit 25. Odd-numbered bits are longitude, so this is longitude bit 13: Orsay is just west of a split line, the Louvre just east.
3. Louvre: 11011 = v, 10100 = n, so u09tvn. Orsay: 11010 = u, 11110 = y, so u09tuy. They share a 4-character prefix and sit in neighboring 6-character cells.

Each character adds 5 bits, alternating which coordinate gets the extra bit, so cells alternate between roughly square and 2:1. For example, 4 characters are 20 bits, 10 per coordinate: the cell is 360/1,024 = 0.35 degrees of longitude by 180/1,024 = 0.18 degrees of latitude, which at 111.19 km per degree is 39.1 km by 19.5 km at the equator. A fifth character gives longitude 13 bits and latitude 12, so both sides become 0.044 degrees, a square. The Elasticsearch docs list worst-case cell sizes at the equator:

- length 4: 39.1 km x 19.5 km
- length 5: 4.9 km x 4.9 km
- length 6: 1.2 km x 609.4 m
- length 7: 152.9 m x 152.4 m
- length 12: 3.7 cm x 1.9 cm

Cells get narrower away from the equator. The Louvre's 6-character cell u09tvn spans latitudes 48.85620 to 48.86169 and longitudes 2.32910 to 2.34009: 611 m tall but 804 m wide, not 1.2 km. That is 0.005493 degrees times 111.19 km for the height, and 0.010986 degrees times 111.19 km times 0.658, the cosine of 48.86 degrees, for the width.

**Predict:** Two points in London are 69 m apart, one just east and one just west of the Greenwich meridian (longitude 0), both at latitude 51.5. How many leading geohash characters do they share?

*Answer:* **None.** They encode to `u10hbp` and `gcpuzz`. The very first longitude bit asks 'east or west of 0?', and the answers differ, so every later character differs too. The same happens across the equator (two points 222 m apart encode to `s0p058` and `kpzpgx`), and at the antimeridian and poles. A prefix search alone would treat these neighbors as far apart.

> **key:** A shared geohash prefix guarantees closeness: both points are inside the same cell. The reverse is false: two points can be meters apart and share no prefix, because they straddle a cell boundary. Every correct proximity search must look at neighboring cells, not just one prefix.

**Quiz:** Which statement about two geohashes is always true?
A. If both points share a 6-character prefix at the equator, they are at most about 1.35 km apart
B. If two points are less than 100 m apart, they share at least a 5-character prefix
C. Geohashes that are adjacent in sort order are always in adjacent cells
D. Two points with no shared prefix are at least 1,000 km apart

*Answer:* A. If both points share a 6-character prefix at the equator, they are at most about 1.35 km apart. A shared 6-character prefix means both points are in one cell of 1.2 km x 609.4 m, whose diagonal is about 1.35 km. The other statements fail at cell boundaries: the London pair is 69 m apart with no shared prefix, and the Z-order curve jumps between quadrants.

**Quiz:** You store a geohash string per row and index it with a B-tree. Which query uses that index efficiently?
A. Rows whose geohash is closest to 'u09tvn' in string edit distance
B. Rows within 500 m of a point, using only ORDER BY geohash LIMIT 50
C. Rows whose latitude is between 48.8 and 48.9
D. Rows whose geohash starts with 'u09tv'

*Answer:* D. Rows whose geohash starts with 'u09tv'. A prefix is a contiguous key range ('u09tv' up to the next prefix), which a B-tree scans directly. Edit distance has no geometric meaning, sort order jumps at cell boundaries, and a latitude range is not a prefix of interleaved bits.

## Lesson 4: Radius search: cover with cells, then check exact distance

Every practical geo index answers a radius query in two phases:

1. **Candidate generation.** Use the index to fetch everything in a set of cells (or boxes) that together *cover* the circle. This is cheap and approximate, and it must never miss a true match.
2. **Refinement.** Compute the exact distance (haversine or spheroidal) for each candidate and drop the ones outside the radius, the **false positives**.

The index decides how many candidates you read; the refinement decides correctness.

**Predict:** Rows are indexed by 6-character geohash. A user asks for everything within 500 m of the Louvre, whose cell is u09tvn. You fetch only rows with geohash u09tvn, then filter by haversine distance. What goes wrong?

*Answer:* **You miss most of the matches.** The Louvre sits only 65 m from the north edge of its cell, so the 500 m circle spills into the cells to the north. In the sample on the next figure, the center cell holds just 2 of the 7 true matches.

**Animation: A 500 m query around the Louvre with 6-character geohash cells**
1. The Louvre's own cell u09tvn is 611 m tall and 804 m wide here. The Louvre is 65 m from its north edge, 546 m from the south, 271 m from the east and 533 m from the west.
2. Add the 8 neighbors (Orsay's cell u09tuy is the west one). Each cell is at least 500 m tall and wide, so a 500 m circle around any point in the center cell stays inside this 3 x 3 block.
3. Phase 1. We scatter 100 synthetic points over a 5 x 5 block of cells. The index returns the 36 points that fall in the 9 cells; the other 64 are never read.
4. Phase 2. Haversine distance to each candidate keeps 7 of 36 (shown as matches/candidates). The 29 false positives are discarded. The 7 equal the true count from a full scan.
5. Had we searched only the center cell, we would return 2 of the 7 matches and silently lose the 5 in u09tvp and u09tvr. Edge effects are the rule, not the exception.

**How do you find the 8 neighbors?** Decode the center cell to its box, take the box's center, step one full cell height and width in each of the 8 directions, and encode those points at the same length. For u09tvn that gives exactly the 8 cells in the figure.

Two edges need care. Stepping east from a cell that touches longitude 180 lands past 180, so wrap the longitude: the east neighbor of `xbpbpb` (on the equator at 180) is `800000`, with no shared prefix. Stepping north from a cell that touches a pole lands past 90 degrees, and there is no such cell: the true neighbors are across the pole, on the opposite meridian, so circles that contain a pole need the full-longitude band from lesson 1. The lab in lesson 10 implements and tests this.

**Choosing a precision.** The 3 x 3 trick is safe when the cell's height and width, *at your latitude*, are both at least the radius r: a query point can sit on the center cell's edge, and the circle then reaches r past it, so each neighbor must be at least r deep. Measure the width at the cell's poleward edge, where it is narrowest, and keep a small margin: lesson 1 showed the circle's east-west reach is slightly more than r/(R cos phi). So pick the longest geohash whose cells are still at least r on both sides.

- Cells too small for r: 9 cells no longer cover the circle, and you need a larger ring of cells.
- Cells much larger than r: always correct, but you read far more candidates than needed.

**Animation: Overfetch of a 3 x 3 covering vs query radius**
1. Simplified model with square cells of side s. The 3 x 3 block reads 9 s squared of area to answer a circle of area pi r squared. Right of the line r = s, 9 cells no longer cover the circle.
2. At the best radius, r = s, the block is 9/pi = 2.86 times the circle, so at best 1 in 2.86 candidates (35%) is a match and about 65% are false positives. At r = s/4 it is 9 x 16/pi = 46 times.
3. Smaller cells (s = 150 m, about geohash 7) fit small radii. Each geohash character divides cell area by 32, and the shorter side shrinks by 8, then 4, in turn (4.9 km, 609 m, 152 m), so your cells can be several times larger than ideal.
4. Large cells (s = 1000 m) are safe for any radius up to 1 km but waste work on small queries. Real systems often use a mix of cell sizes to cover a circle more tightly.

Real systems hide this pattern behind one call. In PostGIS it is `ST_DWithin`, read 'distance within': ST_DWithin(a, b, r) is true when a and b are at most r apart. The ST_ prefix comes from SQL/MM, the SQL standard for spatial data, and PostGIS uses it for almost all its functions. It 'includes a bounding box comparison that makes use of any indexes', then runs the exact distance test; on `geography` the distance is in meters. Elasticsearch has a [geo_bounding_box](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-geo-bounding-box-query.html) query and a `geo_distance` query that matches points within a distance of a center.

```
-- PostGIS: GiST index, then an index-aware radius filter (meters on geography)
CREATE INDEX sensors_loc_gix ON sensors USING GIST (location);

SELECT id, reading
FROM sensors
WHERE ST_DWithin(location,
                 ST_MakePoint(2.336389, 48.861111)::geography,
                 500);

-- Elasticsearch: the same question on a geo_point field
-- GET /sensors/_search
-- { "query": { "bool": { "filter": {
--     "geo_distance": { "distance": "500m",
--       "location": { "lat": 48.861111, "lon": 2.336389 } } } } } }
```
*Note the coordinate order: ST_MakePoint takes longitude first, as do GeoJSON (the JSON format for map data) and WKT (Well-Known Text, which writes a point as POINT(2.336389 48.861111)).*

> **warn:** `WHERE ST_Distance(a, b) < 500` gives the right answer but cannot use the spatial index, so it scans every row. The PostGIS docs pair them deliberately: use `ST_DWithin` to limit the search with the index, then `ST_Distance` only for sorting the few survivors.

**Quiz:** Near the Louvre, 7-character geohash cells are about 153 m tall and 100.5 m wide. Which precision should a 100 m radius query use with a 3 x 3 covering?
A. Length 6, because longer geohashes are always slower
B. Length 7, the longest whose cells are at least 100 m on both sides here
C. Length 8, because smaller cells mean fewer false positives
D. Any length works, since 9 cells always cover the circle

*Answer:* B. Length 7, the longest whose cells are at least 100 m on both sides here. Length 7 cells are just over 100 m in both directions, so the 3 x 3 block is guaranteed to cover the circle with the least overfetch. Length 8 cells (about 19 to 38 m) are smaller than the radius, so 9 of them miss matches. Length 6 is correct but reads many more candidates.

**Quiz:** A teammate's 'nearby drivers' query returns all drivers whose geohash starts with the rider's 6-character geohash, then sorts by haversine distance. Riders near cell edges complain that close drivers never appear. What is the bug?
A. Haversine is inaccurate under 1 km and should be replaced by Euclidean distance
B. Geohash should be computed latitude first, not longitude first
C. Only the center cell is searched, so drivers in the 8 neighboring cells are never candidates
D. The prefix should be longer so cells are smaller

*Answer:* C. Only the center cell is searched, so drivers in the 8 neighboring cells are never candidates. Candidate generation must cover the whole circle. A rider near an edge has close drivers in neighboring cells, which share a shorter prefix or none at all. A longer prefix makes it worse; the fix is the center cell plus its 8 neighbors at a precision matched to the radius.

## Lesson 5: Better cells on the sphere: S2 cubes and H3 hexagons

Geohash cells are rectangles in degrees, so they inherit every flaw from lesson 1: their width shrinks with latitude, they break at the antimeridian and poles, and the Z-order curve jumps. Two widely used systems fix this by building cells on the sphere itself: Google's **S2** and Uber's **H3**. Both are **discrete global grids**: hierarchies of cells that tile the whole Earth, each cell named by a 64-bit integer.

**S2** projects the six faces of a cube onto the unit sphere (a sphere of radius 1, scaled to the Earth afterwards). Each face is level 0; every cell splits into 4 children, down to level 30. The limit comes from the 64-bit ID: 3 bits name the face, each level adds 2 bits that say which of the 4 children, so 30 levels use 60 bits, and 1 final marker bit shows where the level ends. There are $6 \cdot 4^{30}$ leaf cells, about 6.9 x 10^18. The Earth's surface, 4 pi R squared, is about 510 million km squared, so each leaf covers about 0.74 cm squared, roughly 1 cm across.

Cell edges are geodesics, straight lines on the sphere. Cells are numbered along the **S2 curve**: six Hilbert curves linked into one loop over the sphere, so nearby cell IDs are nearby on the ground. A Hilbert curve, described by David Hilbert in 1891, is another path that visits every cell of a grid once, built from U shapes instead of Z shapes. Within a level, cell areas vary: level 13 cells range from 0.76 to 1.59 km squared, averaging 1.27.

**Animation: Hilbert order on a 4 x 4 grid**
1. A Hilbert curve visits the same 16 cells as the Z-order grid in lesson 3, but in a U-shaped pattern instead of a Z.
2. Every consecutive pair is adjacent: 3 then 4 steps up, 7 then 8 steps right. A Z-order curve jumps between 3 and 4; a Hilbert curve never jumps, so a range of IDs is one connected region.
3. It is still a curve through 2D space, so some neighbors are far apart in order: cells 2 and 13 touch. No 1D ordering keeps all neighbors close, so S2 queries still use several cell ranges.

To query a region, S2 computes a **covering**: a small set of cells, possibly at mixed levels, whose union contains the region. A cap (a circle on the sphere) covered by one cell can waste a lot of area; the [S2 coverings examples](http://s2geometry.io/devguide/examples/coverings) show a 4-cell covering of a 500 km cap, placed on an edge between two cube faces, that covers about 10 times the cap's area, which the page calls about the worst case for 4 or more cells (the header's measured worst case is 14.41, next figure), and more cells hug the shape tighter. With fewer than 4 cells there is no useful bound. Each cell becomes one key range in the index, and refinement removes the extra area.

The covering is tuned with a few options on `S2RegionCoverer` ([source and docs](https://github.com/google/s2geometry/blob/master/src/s2/s2region_coverer.h)): `max_cells` (default 8) caps how many cells it returns, `min_level` and `max_level` bound the cell sizes, and `level_mod` restricts levels to steps of 1, 2 or 3. Fewer cells means fewer index ranges to scan but more extra area, so more false positives to refine away, the same trade-off as picking a geohash length in lesson 4. It can also compute an **interior covering**, cells entirely inside a region, which lesson 9 uses for geofences.

**Animation: S2 covering area / cap area, by max_cells**
1. Median ratio of covering area to cap area over 100,000 random caps, as published in the S2RegionCoverer header. With the default 8 cells the covering is about twice the cap.
2. Worst case over the same caps. 4 cells can cover 14 times the cap; 20 cells stay under 2. Below 4 cells there is no useful bound (the header lists 215,518 for 3 cells).
3. Percent of candidates that are false positives, 1 minus 1/ratio at the median, for evenly spread points: 70% with 4 cells, 49% with 8, 30% with 20, 10% with 100.

**H3** builds a hexagonal grid on the faces of an icosahedron, the regular solid with 20 triangular faces and 12 vertices, and projects it onto the sphere. Resolution 0 has 122 base cells: 110 hexagons and 12 pentagons. Each finer resolution uses **aperture 7**: a hexagon has 7 children, each about 1/7 the area, through resolution 15. Aperture is the grid term for how many times smaller cell areas get at each finer resolution. Every resolution has exactly 12 pentagons, centered on the icosahedron's vertices, which are placed in the ocean.

Resolution r has $2 + 120 \cdot 7^r$ cells. Here is where that comes from. Each hexagon has 7 children, and each pentagon has 6: one pentagon and 5 hexagons. So with c cells at one resolution, 12 of them pentagons, the next resolution has 7 x (c minus 12) plus 6 x 12, which is 7c minus 12 cells. From the 122 base cells, that gives 7 x 122 minus 12 = 842 at resolution 1. The formula 2 + 120 x 7^r fits: it gives 122 at r = 0, and putting it into 7c minus 12 gives 14 + 120 x 7 to the power r + 1, minus 12, which is the same formula one resolution up.

Why hexagons? Squares have two neighbor distances (edge and corner neighbors) and triangles have three, but all 6 neighbors of a hexagon are the same distance away ([H3 aggregation](https://h3geo.org/docs/highlights/aggregation/)). Rings of neighbors approximate circles, which simplifies smoothing, movement and radius queries: `gridDisk(cell, k)` returns every cell within k steps, and `gridDisk(cell, 1)` is the cell plus its 6 neighbors, the hexagonal version of our 3 x 3 block. Its safe radius is set by the edge length, not the width: a point on a corner of the center cell is only one edge length from the outside of the 7-cell disk, so `gridDisk(cell, 1)` is safe only for r up to the edge length (lesson 10 works it for 500 m).

**Animation: Cell areas across systems (log10 of square meters)**
1. Geohash at the equator, from the Elasticsearch table. Each step of 1.0 on this scale is 10 times the area; each extra geohash character divides area by 32, about 1.5 steps.
2. H3 average hexagon areas: 5.16, 0.737, 0.105 and 0.015 km squared. Each resolution divides area by 7 (0.85 steps), a finer ladder than geohash.
3. S2 average areas: 1.27 km squared at level 13, 0.32 at level 14. Each level divides area by 4 (0.6 steps), the finest ladder of the three.
4. A 500 m circle is 0.785 km squared; geohash 6 (0.731), H3 res 8 (0.737) and S2 levels 13 to 14 are near it. Equal area is not the safety rule: H3 res 8 with gridDisk(cell, 1) can miss matches at 500 m (lesson 10). Areas are averages.

> **warn:** H3 parent containment is only approximate. Seven hexagons cannot exactly tile a larger hexagon, so a child cell's area can stick out of its parent's boundary. The index hierarchy is exact logically (truncating an ID always gives the same parent), so aggregating by parent ID is consistent, but do not treat a parent's polygon as the exact union of its children.

> **key:** All three systems are the same idea as lesson 4: name cells with integers, cover the query with cells, read those cells, then refine. S2 and H3 trade geohash's simplicity for cells that behave well everywhere on the sphere, including poles and the antimeridian.

**Quiz:** You aggregate ride pickups into cells and smooth each cell's count with its immediate neighbors. Why might you pick H3 over geohash here?
A. Every H3 cell's neighbors are all the same distance from it, so equal smoothing weights make sense
B. H3 cells all have exactly the same area at every resolution
C. H3 IDs sort so that every pair of neighbors has consecutive IDs
D. H3 has no pentagons, so every cell has 6 neighbors

*Answer:* A. Every H3 cell's neighbors are all the same distance from it, so equal smoothing weights make sense. Hexagon neighbors are equidistant, unlike square cells, whose diagonal neighbors are farther than edge neighbors. H3 cell areas vary (up to about 2 times within a resolution), no ordering makes all neighbors consecutive, and every resolution has exactly 12 pentagons with 5 neighbors each.

**Quiz:** How many cells does H3 resolution 2 have in total?
A. 122
B. 854
C. 842
D. 5,882

*Answer:* D. 5,882. c(r) = 2 + 120 x 7^r, so c(2) = 2 + 120 x 49 = 5,882. 122 is resolution 0 and 842 is resolution 1. The 12 pentagons are included in the count.

## Lesson 6: Tree indexes: R-trees, PostGIS GiST and Lucene BKD

Grids fix their cell boundaries in advance, whatever the data looks like. Antonin Guttman's 1984 paper at SIGMOD (the conference of the ACM Special Interest Group on Management of Data) introduced the **R-tree**, an index that adapts to the data. It is a height-balanced tree like a B-tree, meaning every leaf sits at the same depth, but each entry holds a rectangle: in a leaf, the smallest rectangle containing one object (its **bounding box**); in an inner node, the smallest rectangle containing everything in the child. Every node except the root holds between m and M entries, with m at most M/2. M is how many entries fit in one node, which Guttman sized to a disk page. Keeping m at most M/2 means a full node that overflows to M + 1 entries can always be split into two nodes that each still hold at least m. This lesson shows how the tree is searched; lesson 7 shows how it is built.

**Animation: Searching an R-tree for rectangles that overlap a query S**
1. A small R-tree in the style of Guttman's figure. Each label is a rectangle; a node's rectangle encloses all rectangles below it. Leaves point to the actual rows.
2. Search starts at the root and tests the query rectangle S against R1 and R2. In this example S overlaps R1 only, so the whole R2 subtree is skipped.
3. Inside R1, S overlaps both R3 and R4. Unlike a B-tree, sibling rectangles can overlap, so the search may descend several subtrees. That is why R-trees have no tight worst-case bound.
4. At the leaves, each entry's bounding box is tested against S. Matches are candidates only: a bounding box can overlap S while the actual shape does not, so an exact test follows.

PostGIS builds its spatial index with PostgreSQL's **GiST** (generalized search tree) framework, using an R-tree structure. The PostGIS workshop is explicit that spatial indexes 'index the bounding boxes of the features', and queries run in two passes: the index answers 'which boxes intersect?' and an exact test answers 'which shapes intersect?'. The overlap operator, written as two ampersands, is the index-only box test: it is true when two bounding boxes intersect. In the workshop's West Village example, summing population with that box test gives 49,821; with the exact `ST_Intersects`, 26,718.

Lucene, the library under Elasticsearch, indexes points with a **block k-d tree (BKD tree)**. A k-d tree (k-dimensional tree, from Jon Bentley in 1975) is a binary tree over points in k dimensions: each node splits its region in two along one coordinate, so for map points (k = 2) the splits are north-south or east-west lines. The block version keeps many points per leaf, stored together on disk. It recursively splits the space along the dimension with the widest range until a cell holds at most a fixed number of points (512 by default in the current [BKDConfig](https://github.com/apache/lucene/blob/main/lucene/core/src/java/org/apache/lucene/util/bkd/BKDConfig.java)), then writes each cell as a leaf block on disk. At query time, leaf blocks fully inside the shape are collected without testing each point; only blocks that cross the boundary are checked point by point. Dense areas get small cells automatically.

**Quadtrees and SP-GiST.** A **quadtree** splits a cell into four at every node. In Finkel and Bentley's original 1974 **point quadtree** ([Acta Informatica](https://doi.org/10.1007/BF00288933)) each node holds one point and splits its cell at that point, so cells are unequal rectangles; a **region quadtree** splits into four equal quadrants, the tree lesson 3's geohash bits walk down. PostgreSQL builds them with **SP-GiST** (space-partitioned GiST), for unbalanced trees such as quad-trees, k-d trees and tries that "repeatedly divide the search space into partitions that need not be of equal size". For the built-in `point` type, `quad_point_ops` is the default and `kd_point_ops` uses a k-d tree ([PostgreSQL docs](https://www.postgresql.org/docs/current/spgist.html)). GiST's R-tree differs: it is height-balanced and groups the data into rectangles that may overlap, while SP-GiST divides the space itself. PostGIS accepts `USING SPGIST` on geometry (still indexing bounding boxes), but its [manual](https://postgis.net/docs/using_postgis_dbmanagement.html) says it has no KNN support yet.

> **tip:** Lucene's [LatLonPoint](https://lucene.apache.org/core/9_0_0/core/org/apache/lucene/document/LatLonPoint.html) stores each coordinate as a 4-byte (32-bit) integer, so values lose some precision. Splitting 180 degrees of latitude into 2^32 steps gives steps of about 4.19e-8 degrees (roughly 5 mm, at 111.19 km per degree); 360 degrees of longitude gives 8.38e-8 degrees (roughly 9 mm at the equator). Fine for maps, worth knowing if you compare stored values for equality.

**Choosing an approach:**

- **Relational data, polygons, joins:** PostGIS with a GiST index and `ST_DWithin` or `ST_Intersects`.
- **Search engine filters and sorting by distance:** Elasticsearch or Lucene geo queries on BKD-indexed points.
- **Aggregation, heatmaps, joining datasets by area:** H3 or S2 cell IDs stored as plain integer columns, which any database or key-value store can group by.
- **A key-value store with only ordered keys:** geohash or S2 cell ranges as key prefixes, plus the 9-cell (or covering) query and a distance filter.
- **Data across many machines:** shard by S2 or H3 cell ID so a query touches only the shards it covers. Dense city cells get hot; split a hot cell into its finer children (for hot keys in general, see the consistent-hashing-hot-keys course).
- **Positions updated every few seconds (ride-hail):** in an R-tree an update is a delete plus a reinsert (Guttman). A cell-keyed in-memory map changes only when an object enters a new cell.

**Quiz:** What makes R-tree search different from B-tree search?
A. R-trees store points only, while B-trees store rectangles
B. R-trees need periodic full rebuilds after inserts, while B-trees do not
C. Sibling rectangles may overlap, so one query can follow several child pointers at the same node
D. R-trees answer queries with the exact geometry, so no refinement step is needed

*Answer:* C. Sibling rectangles may overlap, so one query can follow several child pointers at the same node. In a B-tree, key ranges of siblings are disjoint, so search follows one path. R-tree rectangles can overlap, so search descends every child whose rectangle overlaps the query. Guttman designed R-trees for dynamic inserts and deletes with no periodic reorganization required (lesson 7 shows a rebuild can still give a better tree), and they index bounding boxes, so an exact test still follows.

**Quiz:** A PostGIS query uses `geom && query_box` to count census blocks in a neighborhood and gets a much larger number than expected. Why?
A. The GiST index is stale and needs VACUUM ANALYZE
B. && compares bounding boxes only, so blocks whose boxes touch the neighborhood's box are counted even if the shapes do not intersect
C. && uses meters while the data is in degrees
D. && rounds coordinates to 4-byte integers

*Answer:* B. && compares bounding boxes only, so blocks whose boxes touch the neighborhood's box are counted even if the shapes do not intersect. && is the index-only bounding box test. It is the fast first pass; an exact predicate like ST_Intersects must refine the result. Statistics affect the plan's speed, not which rows match.

## Lesson 7: Building an R-tree: insertion, node splits and bulk loading

Lesson 6 searched a tree that was already built. The same rectangles can be arranged into many different R-trees, and the arrangement decides how many nodes a query must read: Leutenegger and colleagues note that an R-tree built from a given set of objects is by no means unique. So how does a tree get its shape?

Guttman's **Insert** works like a B-tree insert. Walk down to a leaf (**ChooseLeaf**), add the entry, and if the leaf now holds M + 1 entries, **split** it into two. Then walk back up (**AdjustTree**), enlarging each parent's rectangle to cover the new entry and adding the new node from a split, which can overflow the parent in turn. If the root splits, a new root is made and the tree grows one level taller.

**ChooseLeaf** decides where a new rectangle goes. At each inner node, pick the child whose rectangle needs the **least area enlargement** to include it; break ties by the smallest area. For example, a point that fits inside child A (enlargement 0) goes to A, even if child B is closer to its center. The goal is to keep covering rectangles small, so that fewer of them overlap any future query.

**Splitting.** A full node holds M + 1 entries that must go into two nodes, each with at least m. Guttman wants the two new rectangles to have the smallest total area, because a search must open every node whose rectangle overlaps the query. Trying every grouping means about $2^{M-1}$ cases, so Guttman also gives a **quadratic split**:

1. **PickSeeds:** for every pair, compute d = area of the rectangle covering both, minus each one's own area: the space the pair would waste together. The pair with the largest d starts the two groups.
2. **PickNext:** for each remaining entry, compute how much each group's rectangle would grow to take it, d1 and d2. Pick the entry with the largest difference between d1 and d2, the one with the clearest preference.
3. Add it to the group that grows less (ties: smaller area, then fewer entries). Repeat, but if a group needs all the remaining entries to reach m, give them to it.

A worked split with M = 4 and m = 2. A leaf holds four rectangles and a fifth arrives, written as (x1, y1, x2, y2): A (0, 0, 2, 2), B (1, 1, 3, 3), C (7, 7, 9, 9), D (8, 6, 10, 8) and E (4, 3, 6, 5). A and B sit at the bottom left, C and D at the top right, E in between.

**Animation: Guttman's quadratic split on 5 rectangles (M = 4, m = 2)**
1. PickSeeds computes the wasted area d for all 10 pairs. A and C together need a 9 by 9 box, 81, minus their own areas 4 and 4: d = 73, the largest. They seed groups 1 and 2.
2. PickNext, round 1. Growth of group 1 (A) or group 2 (C): B 5 or 60, D 76 or 5, E 26 or 26. D has the biggest difference (71), so it goes first, to group 2, whose box becomes (7, 6, 10, 9).
3. Round 2: B grows group 1 by 5 or group 2 by 63, a difference of 58; E grows them by 26 or 27. B goes to group 1, whose box becomes (0, 0, 3, 3).
4. Round 3: E grows group 1 by 21 or group 2 by 27, so it joins group 1. Result: {A, B, E} in a box of area 30 and {C, D} in a box of area 9, and the two boxes do not overlap at all.

**Predict:** Suppose a careless split put {A, C} in one node and {B, D, E} in the other. How big are the two boxes, and what does that do to searches?

*Answer:* **Areas 81 and 63, overlapping by 56**, against 30 and 9 with no overlap for Guttman's split. Almost any query in the middle of the space now overlaps both boxes, so the search must descend into both children, which is exactly the cost lesson 6 warned about. Overlap between siblings is what makes R-tree search slow, and good splits keep it small.

**The R-star tree** (`R*-tree`; Beckmann, Kriegel, Schneider and Seeger, SIGMOD 1990) improves both decisions after testing many variants. Its ChooseSubtree, at the level just above the leaves, picks the child whose **overlap** with its siblings grows least, not its area. Its split sorts entries along each axis, chooses the axis whose candidate splits have the smallest total **margin** (perimeter), then the split with the least overlap; m = 40% of M worked best. And on the first overflow at a level it uses **forced reinsert**: it removes the 30% of entries farthest from the node's center and inserts them again, so early bad placements get a second chance. SQLite's `R*Tree` module is named after this design.

**Bulk loading.** When the data is known up front, building by sorting beats inserting one at a time. Leutenegger, Edgington and Lopez (ICDE 1997) proposed **STR** (Sort-Tile-Recursive) for r rectangles and n entries per node:

1. P = ceil(r / n) leaves are needed; let S = ceil(sqrt(P)).
2. Sort by x (center) and cut into S vertical slices of S x n rectangles.
3. Sort each slice by y and pack runs of n into leaves.
4. Repeat on the leaves' rectangles to build each level above, up to the root.

Every slice except the last holds exactly S x n rectangles, so every node is full except possibly the last one at each level. The paper reports up to 50% fewer disk accesses than the best earlier packing (Hilbert sort) on uniform or mildly skewed data, and about the same on highly skewed data.

```
import math, random

def str_leaves(points, n):
    """Sort-Tile-Recursive, leaf level only."""
    P = math.ceil(len(points) / n)       # number of leaves
    S = math.ceil(math.sqrt(P))          # number of vertical slices
    pts = sorted(points)                 # by x
    leaves = []
    for s in range(0, len(pts), S * n):  # a slice is a run of S*n points
        sl = sorted(pts[s:s + S * n], key=lambda p: p[1])   # by y
        leaves += [sl[k:k + n] for k in range(0, len(sl), n)]
    return leaves, math.ceil(len(pts) / (S * n))   # slices actually cut

random.seed(11)
pts = [(random.random() * 1000, random.random() * 1000)
       for _ in range(10_000)]
leaves, slices = str_leaves(pts, 50)
sizes = [len(l) for l in leaves]
print(slices, "slices,", len(leaves), "leaves of", min(sizes), "to", max(sizes))
```
*STR's leaf level in Python, run as shown. 10,000 points with 50 per node: S = 15, but runs of S x n = 750 points use up the data in 14 slices (the last holds 250), giving 200 leaves, every leaf full.*

**Animation: One-by-one insertion vs STR (10,000 points, M = 50)**
1. Leaf count. STR packs exactly 10,000 / 50 = 200 full leaves. Guttman's insert (quadratic split, m = 20) leaves nodes about 69% full, so it needs 291; inserting in sorted x order is worse, 342.
2. Total overlap between leaf rectangles, as a share of the whole space: 11.4% and 15.5% for insertion, 0 for STR, whose leaves tile each slice without overlapping.
3. Nodes read per query for 1,000 random 50 x 50 boxes in the 1,000 x 1,000 space: 7.9, 9.3 and 5.1. Fewer, fuller, non-overlapping leaves mean fewer reads. Measured with our from-scratch Python trees.

Real systems use both paths. A PostGIS GiST index takes inserts as rows arrive. Lucene's BKD tree (lesson 6) is built once, by recursive splitting, each time a segment (an immutable batch of newly indexed documents) is written; the Elastic blog notes that Lucene never needs to rebalance or delete from it because of its write-once, per-segment design; segments are merged, never edited in place. Building in one pass from all the data is the same advantage STR has over one-by-one insertion.

> **warn:** Misconception: an R-tree tunes itself. Its shape depends on insertion order and split rules, and it can degrade: inserting points sorted by x gave 342 leaves and 18% more node reads than random order in our test. For static or rarely changing data, bulk load it (or rebuild the index) instead.

**Quiz:** ChooseLeaf must place a new point. Child R1 would grow by 12 square units, child R2 by 0 (the point is already inside it), and R3 by 3. R2 is the largest of the three. Where does the point go?
A. R3, because it is smallest after growing
B. R2, because it needs no enlargement
C. R1, because it is farthest from overflowing
D. Into all three, since R-tree rectangles may overlap

*Answer:* B. R2, because it needs no enlargement. Guttman's rule is least area enlargement first; area only breaks ties. R2 needs no growth at all. Each object is stored once; overlap between rectangles is allowed, but an entry lives in one leaf.

**Quiz:** STR packs 1,000,000 points into nodes of 100. How many vertical slices does it cut at the leaf level, and how many points are in each?
A. 1,000 slices of 1,000 points
B. 10,000 slices of 100 points
C. 10 slices of 100,000 points
D. 100 slices of 10,000 points

*Answer:* D. 100 slices of 10,000 points. P = 1,000,000 / 100 = 10,000 leaves, and S = sqrt(10,000) = 100 slices. Each slice holds S x n = 100 x 100 = 10,000 points, which pack into 100 leaves after sorting by y.

## Lesson 8: k nearest neighbors: growing rings and best-first tree search

'The 5 closest drivers' has no radius. The 'nearby drivers' bug in lesson 4 was really this query in disguise. A **k-nearest-neighbor** (KNN) query asks for the k points closest to q, however far they are.

Guessing a radius fails both ways: too small and fewer than k points come back; too large and the index returns thousands of candidates to sort. Two methods avoid guessing: grow rings of cells until a stopping rule is met, or search a tree in order of distance.

**Predict:** We scatter 100 new synthetic points over the 5 x 5 block of 6-character geohash cells around the Louvre and ask for k = 3. The Louvre's own cell holds exactly 3 points, at 365, 534 and 693 m. Are those the 3 nearest?

*Answer:* **No.** The Louvre is only 65 m from its cell's north edge, so a point just across that edge could be 66 m away and would never be seen. After also searching the 8 neighbors (34 points), the true 3 nearest are at 263, 305 and 322 m: none of the first three survive. Finding k candidates is not the same as finding the k nearest.

**The stopping rule.** After searching a block of cells, every unsearched point lies outside it, so it is at least e away, where e is the distance from q to the nearest edge of the searched block. Let d_k be the distance of the k-th closest candidate so far. If d_k is at most e, no unsearched point can beat it: stop. Otherwise add the next ring of cells and check again.

In the example, ring 0 gives d_3 = 693 m against e = 65 m, so continue. Ring 1 (the 3 x 3 block) gives d_3 = 322 m against e = 676 m (65 m plus one 611 m cell height to the north), so stop: the answer is final.

**Animation: Ring expansion for k = 3 around the Louvre**
1. Columns: points read, the 3 best distances in meters, then e, the distance to the nearest unsearched cell. The center cell gives 3 points, but d_3 = 693 m is far beyond e = 65 m.
2. Add ring 1: 34 points read. The best three are now 263, 305 and 322 m, all from neighboring cells, and d_3 = 322 m is below e = 676 m.
3. Stop: every point outside the 3 x 3 block is at least 676 m away, so none can enter the top 3. Simplified: e uses the four straight-line distances to the block's edges.

With H3 the rings are hexagonal: `gridRing(cell, k)` returns the hollow ring exactly k steps away and `gridDisk(cell, k)` the filled disk ([H3 traversal docs](https://h3geo.org/docs/api/traversal)). The rings grow evenly because all 6 neighbors of a hexagon are equally far, center to center. The stopping rule still needs e, the distance from q to the outside of the disk: on regular hexagons of edge a, q on a corner of its cell is only a from the outside of `gridDisk(cell, 1)`, about 2.65a for k = 2 and 4a for k = 3. H3 cells are not exactly regular, so keep a margin.

**Best-first search on a tree.** Hjaltason and Samet (Symposium on Spatial Databases, 1995) replace the usual recursion with one **priority queue** (a queue that always hands back its smallest key first) that holds both tree nodes and objects, keyed by distance from q. A node's key is **MINDIST**, the smallest possible distance from q to its rectangle (0 if q is inside). Repeatedly pop the closest entry: an object popped is the next nearest neighbor, so report it; a node popped is expanded by pushing its children.

This is correct because a rectangle's MINDIST is never larger than the distance to anything inside it, so nothing unseen can be closer than the queue's head. And k need not be fixed: keep popping to get the next neighbor.

$$
\text{MINDIST}(q, R) = \sqrt{\max(x_1 - q_x,\ 0,\ q_x - x_2)^2 + \max(y_1 - q_y,\ 0,\ q_y - y_2)^2}
$$
*Distance from point q to rectangle R = (x1, y1, x2, y2). Along each axis the gap is how far q is outside the rectangle's range, or 0 if it is within it.*

A small tree to trace. Twelve points on a 10 x 10 plane are packed by STR into three leaves of 4: L1 (1, 1, 6, 3) holds a, b, e, g; L2 (8, 2, 9, 9) holds h, i, j, k; L3 (1, 5, 5, 9) holds c, d, f, l. The query is q = (6, 6) with k = 2. Distances: f at (5, 8) is 2.24 away, h at (8, 4) is 2.83, k at (9, 7) is 3.16.

**Animation: Best-first KNN: the priority queue, k = 2**
1. Pop the root and push its three leaves with their MINDIST: L3 is 1.0 away (q is just right of it), L2 is 2.0, L1 is 3.0.
2. Pop L3, the closest entry, and push its points by true distance: f 2.24, l 4.12, d 4.24, c 5.39. L2 at 2.0 is still ahead of f.
3. Pop L2 and push h 2.83, k 3.16, j 3.61, i 5.0. Now a point, f, heads the queue.
4. Pop f, then h: two objects, so k = 2 is done. L1 was never opened: its MINDIST, 3.0, is larger than h's 2.83, so nothing inside it could have been closer.

**In real systems.** PostGIS's `<->` operator in `ORDER BY geom <-> point LIMIT k` gives index-assisted true KNN (since 2.2). The docs note two catches: the index is used only when one side is a constant, and for `geography` the operator returns sphere rather than spheroid distance. To find the nearest neighbor of every row in another table, the PostGIS workshop runs that query once per row with a `CROSS JOIN LATERAL`.

Elasticsearch [sorts](https://www.elastic.co/guide/en/elasticsearch/reference/current/sort-search-results.html) hits by `_geo_distance` (arc by default; plane is faster but inaccurate over long distances and near the poles). Adding a `geo_distance` filter caps how many documents get sorted.

```
-- PostGIS: 3 nearest streets to a point, index-assisted
SELECT name, geom <-> 'SRID=26918;POINT(583571.9 4506714.3)'::geometry AS dist
FROM nyc_streets
ORDER BY dist
LIMIT 3;

-- Nearest street for every subway station: one KNN probe per row
SELECT s.name, st.name AS street, st.dist
FROM nyc_subway_stations s
CROSS JOIN LATERAL (
  SELECT name, geom <-> s.geom AS dist
  FROM nyc_streets
  ORDER BY dist
  LIMIT 1
) st;
```
*Adapted from the PostGIS workshop on nearest-neighbor searching, which shows EXPLAIN output with an index scan ordered by the <-> distance. The workshop data is in UTM zone 18 (SRID 26918), so distances are in meters.*

> **warn:** KNN on `geometry` in SRID 4326 ranks by degrees. At 60 degrees north a point 1 km east is 0.018 degrees away and a point 1.5 km north is 0.0135 degrees, so the farther northern point ranks first. Use geography or a projected SRID (lesson 2).

> **tip:** These trees prune well in 2 or 3 dimensions. For embeddings with hundreds of dimensions, rectangles stop separating anything and exact tree search reads most of the data; that problem is covered in the vector search and ANN course (study-vector-search-and-ann-hnsw).

**Quiz:** Ring expansion for k = 5 has searched a 3 x 3 block. It holds 9 candidates, the 5th closest at 420 m, and the nearest unsearched cell edge is 380 m away. What next?
A. Search the next ring: a point just outside the block could be as close as 380 m, which beats 420 m
B. Stop, since 9 candidates are more than k = 5
C. Stop, because 420 m and 380 m are within 10% of each other
D. Restart with smaller cells

*Answer:* A. Search the next ring: a point just outside the block could be as close as 380 m, which beats 420 m. Stopping needs d_k at most e. Here d_5 = 420 m is greater than e = 380 m, so an unseen point at 381 m would belong in the answer. Having more than k candidates proves nothing; only the distance test does.

**Quiz:** In the best-first trace, leaf L1 had MINDIST 3.0 and was never opened. When would it have been opened?
A. Never: leaves farther than the first leaf are always skipped
B. Only if L1 held more points than L3
C. If the 2nd nearest point found so far had been farther than 3.0, since the queue pops L1 before any entry with a larger key
D. Only if q were inside L1

*Answer:* C. If the 2nd nearest point found so far had been farther than 3.0, since the queue pops L1 before any entry with a larger key. The queue pops entries in distance order. L1 is opened as soon as it reaches the head, which happens before any object farther than 3.0 is reported. With k = 2 and h at 2.83, the search finished first. Points inside L1 could be anywhere at 3.0 or more.

## Lesson 9: Polygons and geofences: point-in-polygon, coverings and spatial joins

Delivery apps rarely ask 'within 500 m'. They ask 'is this address inside this delivery zone?', 'which of 300 zones is each of a million GPS pings in?', and 'tell me when a courier leaves the zone'. These are polygon queries, and they follow the same pattern as circles: an index finds candidates, an exact test decides.

Our example zone is an L shape with 6 corners: (0, 0), (8, 0), (8, 3), (4, 3), (4, 6), (0, 6), in hundreds of meters on a local projected grid (lesson 2).

**Ray casting** (the crossing-number test): shoot a ray from the point to the right and count how many polygon edges it crosses. Each crossing switches between outside and inside, so an odd count means inside. The point (2, 4) crosses only the edge from (4, 3) to (4, 6): one crossing, inside. The point (6, 4) crosses nothing: outside.

The subtle case is a ray through a corner. The point (2, 3) sends its ray along y = 3, straight through the corner (4, 3). The rule `(y1 > y) != (y2 > y)` treats each edge as covering its lower end but not its upper end, so a corner is counted exactly once.

**Animation: Ray casting for (2, 3), a ray through a corner**
1. Edges (0,0) to (8,0), (8,0) to (8,3) and (8,3) to (4,3) lie entirely at or below y = 3, so (y1 > 3) and (y2 > 3) are both false: no crossing counted.
2. Edge (4,3) to (4,6): 3 > 3 is false, 6 > 3 is true, so it spans the ray. It crosses at x = 4, right of the point, so hit becomes True.
3. Edge (4,6) to (0,6) is above the ray. Edge (0,6) to (0,0) spans it but crosses at x = 0, left of the point. Final: one crossing, inside, which is correct.
4. The bug this avoids: a rule that counts an edge when min(y1, y2) <= y <= max(y1, y2) also counts edge (8,0) to (8,3) (and must skip the flat edge at y = 3 or divide by zero), giving 2 crossings and the wrong answer, outside.

Points exactly on the boundary are a matter of definition. Our code says (4, 5), on the edge from (4, 3) to (4, 6), is outside; a slightly different rule would say inside. Databases define it precisely. In PostGIS, [ST_Contains](https://postgis.net/docs/ST_Contains.html)(A, B) requires that no point of B is outside A *and* that their interiors share a point, so a polygon does not contain a point on its own boundary. [ST_Covers](https://postgis.net/docs/ST_Covers.html)(A, B) only requires that no point of B is outside A, so boundary points count; the docs recommend it over ST_Contains in general because its definition is simpler. Both automatically include a bounding-box comparison that uses any spatial index, the two-pass pattern of lesson 6.

**Covering a polygon with cells.** A polygon can be turned into cell IDs, just like a circle. H3's [polygonToCells](https://h3geo.org/docs/api/regions/) returns the cells whose **centers** lie inside the polygon. That set is not an exact cover: cells along the edge stick out, and thin slivers inside the edge are left out. The upside is that a set of polygons that tile an area without overlap gives a set of cell sets that also tile it. A newer experimental version adds modes for cells fully contained in the polygon, and cells that overlap it at all.

S2 offers both directions: `GetCovering` returns cells whose union contains the region, and `GetInteriorCovering` returns cells entirely inside it.

> **key:** The fast geofence pattern: precompute which cells are entirely inside one zone (interior cells) and which touch a boundary. A ping in an interior cell is answered by a lookup with no geometry at all; only pings in boundary cells run the exact point-in-polygon test.

**Spatial joins.** Assign 200,000 synthetic pings to 300 zones (a 20 x 15 grid of irregular four-sided zones that tile a 2 km x 1.5 km area). Three strategies, measured in a Python script:

1. **No index:** test zones in order until one contains the ping. 150.5 exact tests per ping.
2. **Index on zone bounding boxes, then exact test** (what PostGIS does for `JOIN ... ON ST_Contains(zone.geom, ping.geom)` with a GiST index on zones): 1.40 candidate zones per ping, 1.20 exact tests.
3. **Precomputed cell map** on a 10 m grid: 78.8% of cells lie inside one zone, so 78.9% of pings are answered by lookup; the rest fall back to strategy 2. 0.31 exact tests per ping, with zero disagreements.

**Animation: Exact point-in-polygon tests per ping, 300 zones**
1. Without an index, each ping is tested against about half the zones before the right one is found: 150.5 tests.
2. Zoomed in on the indexed strategies (the no-index bar is left out, not zero): box candidates cut it to 1.20 tests; interior cells cut it to 0.31. The cell map costs memory (30,000 cells here) and must be rebuilt when zones change.

**Streaming geofences.** For live vehicles, keep one small state per vehicle: which zone it was last in. On each ping, find its zone with the lookup above and compare. If the zone changed, emit an event: exit from the old zone, enter into the new one. Everything is local to one vehicle, so the work can be partitioned by vehicle ID across machines.

**Animation: Enter and exit events from position pings**
1. A ping arrives. The service maps it to a cell; the cell is interior to zone 17, so no geometry test is needed.
2. It reads the courier's last zone. It was outside every zone, so the state changed.
3. It stores the new state and emits one 'enter zone 17' event. Later pings inside zone 17 change nothing and emit nothing.
4. A ping in a boundary cell runs the exact test; it lands outside, so the service clears the stored zone and emits 'exit zone 17'.

**Quiz:** A delivery zone's edge passes exactly through a customer's address point. Which PostGIS predicate returns true for that customer?
A. Both ST_Contains and ST_Covers
B. Neither, because boundary points are outside by definition
C. ST_Contains only
D. ST_Covers only

*Answer:* D. ST_Covers only. ST_Contains also requires the interiors to share a point, and a point on the boundary has no point in the polygon's interior, so it is false. ST_Covers only requires that no point is outside, so it is true. The docs recommend ST_Covers in general because its definition is simpler.

**Quiz:** You map zones to H3 cells with polygonToCells and assign each ping to the zone of its cell. Some pings near zone edges get the wrong zone. Why?
A. H3 cells overlap each other near pentagons
B. Cells are chosen by whether their center is inside the zone, so an edge cell can include ground from the neighboring zone
C. polygonToCells returns cells at random resolutions
D. H3 IDs are not stable across library versions

*Answer:* B. Cells are chosen by whether their center is inside the zone, so an edge cell can include ground from the neighboring zone. Containment is decided by cell centroids, so the cell set approximates the polygon: edge cells stick out and slivers are missed. Treat edge cells as boundary cells and run an exact test there; only interior cells can be trusted without one.

## Lesson 10: Lab: geohash, neighbors and a radius query from scratch

Time to build lessons 3 and 4 and check them against a brute-force answer. Everything here is plain Python (NumPy only to make the brute force fast) and runs in under a minute on a laptop. No geospatial library is used, so every step is visible.

```
B32 = "0123456789bcdefghjkmnpqrstuvwxyz"

def encode(lat, lon, n):
    lo, hi = [-90.0, -180.0], [90.0, 180.0]   # index 0 = lat, 1 = lon
    out, v, nbits, axis = "", 0, 0, 1        # longitude bit first
    while len(out) < n:
        mid = (lo[axis] + hi[axis]) / 2
        c = (lat, lon)[axis] >= mid
        v = 2 * v + c
        if c: lo[axis] = mid
        else: hi[axis] = mid
        axis, nbits = 1 - axis, nbits + 1
        if nbits == 5:
            out, v, nbits = out + B32[v], 0, 0
    return out

def box(h):  # (lat_lo, lat_hi, lon_lo, lon_hi)
    lo, hi, axis = [-90.0, -180.0], [90.0, 180.0], 1
    for ch in h:
        for k in range(4, -1, -1):
            mid = (lo[axis] + hi[axis]) / 2
            if (B32.index(ch) >> k) & 1: lo[axis] = mid
            else: hi[axis] = mid
            axis = 1 - axis
    return lo[0], hi[0], lo[1], hi[1]

def neighbors(h):
    a, b, c, d = box(h)
    lat, lon, dlat, dlon = (a + b) / 2, (c + d) / 2, b - a, d - c
    out = []
    for dy in (1, 0, -1):
        for dx in (-1, 0, 1):
            y = lat + dy * dlat
            if (dx, dy) == (0, 0) or abs(y) > 90:
                continue                      # no row beyond a pole
            x = (lon + dx * dlon + 180) % 360 - 180   # wrap at 180
            out.append(encode(y, x, len(h)))
    return out

if __name__ == "__main__":      # importing this file prints nothing
    print(encode(48.861111, 2.336389, 6), neighbors("u09tvn"))
    print(neighbors(encode(0.0, 179.999, 6)))
    print(neighbors(encode(89.999, 10.0, 6)))
```
*Save as ghlab.py; the harness imports it. Geohash encode, decode to a box, and the 8 neighbors with longitude wrap and no row beyond a pole. Output: u09tvn and the 8 cells of lesson 4; xbpbpb's 8 neighbors, including 800000 and 800001 across 180; only 5 neighbors of upzpgx at the North Pole.*

The three outputs check the edge cases. Around the Louvre the neighbors match the 3 x 3 block in lesson 4. At the antimeridian, three of the eight neighbors start with 8 or 2 instead of x or r: correct cells with no shared prefix, which a prefix scan would never find. At the pole, the row to the north does not exist, so only 5 cells come back; a circle that reaches over the pole needs the full-longitude band instead.

**Predict:** Next we run the 9-cell query for r = 500 m on 100,000 random points, at latitudes 0, 48.86 and 70, with geohash lengths 5, 6 and 7, and compare against brute force. One combination misses a few matches even though its cells look big enough. Which?

*Answer:* **Length 6 at latitude 70.** Its cells are 611 m tall but only 419 m wide there, because longitude degrees shrink with cos(70) = 0.34. A 500 m circle can reach past the neighboring column, so the 3 x 3 block misses 0.6% of matches. Length 7 misses far more everywhere: its cells are smaller than the radius in both directions, so it is simply the wrong length for 500 m.

```
import math, random
from collections import defaultdict
import numpy as np
from ghlab import encode, neighbors       # the block above

def hav(q, lat, lon):            # works on floats or NumPy arrays
    f1, f2 = np.radians(q[0]), np.radians(lat)
    a = (np.sin((f2 - f1) / 2) ** 2 + np.cos(f1) * np.cos(f2)
         * np.sin(np.radians(lon - q[1]) / 2) ** 2)
    return 2 * 6371000 * np.arcsin(np.sqrt(a))

random.seed(7)
for lat0 in (0.0, 48.86, 70.0):
    w = 0.1 / math.cos(math.radians(lat0))  # 0.1 deg of lat, same in meters
    pts = [(lat0 + random.uniform(-0.1, 0.1), 2.34 + random.uniform(-w, w))
           for _ in range(100_000)]
    qs = [(lat0 + random.uniform(-0.05, 0.05), 2.34 + random.uniform(-w / 2, w / 2))
          for _ in range(200)]
    P = np.array(pts)
    truth = [set(np.flatnonzero(hav(q, P[:, 0], P[:, 1]) <= 500)) for q in qs]
    for n in (5, 6, 7):
        index = defaultdict(list)
        for i, p in enumerate(pts):
            index[encode(*p, n)].append(i)
        cand = found = 0
        for q, t in zip(qs, truth):
            h = encode(*q, n)
            c = [i for cell in [h] + neighbors(h) for i in index[cell]]
            m = {i for i in c if hav(q, *pts[i]) <= 500}
            assert m <= t                  # never a wrong answer...
            cand, found = cand + len(c), found + len(m)
        tot = sum(map(len, truth))         # ...but maybe a missing one
        print(f"lat {lat0:5}  len {n}  candidates/query {cand / 200:8.1f}"
              f"  recall {found / tot:.3f}")
```
*The test harness (run as shown, about 45 s). Every answer the covering returns is checked to be a true match (no false answers), and recall measures how many true matches it found.*

**Animation: 500 m radius queries: candidates per query and recall**
1. Candidates read per query. Each query has about 158 true matches (the points are spread about 202 per square km). Length 5 reads about 90 to 260 times more than needed.
2. Recall, the share of true matches found. Lengths 5 and 6 find all of them, except length 6 at latitude 70 (0.994). Length 7 finds only 27%, 18% and 9%: its cells are smaller than the radius.
3. The last column is the lat/lon box from lesson 1 on the same points (a variant of the harness, not shown; lesson 11 runs it in SQLite). About 201 candidates for 158 matches: 21% false positives, close to 1 minus pi/4.

What the numbers say. At the Louvre's latitude, length 6 is the right choice for 500 m: it is always correct and reads 894 candidates for 158 matches (82% false positives). The bounding box reads 4.5 times fewer, because it hugs the circle instead of snapping to a 3 x 3 block, but it needs a two-dimensional index; geohash needs only an ordered key, which any B-tree or key-value store provides. And the right geohash length depends on latitude: at 70 degrees you must drop to length 5, or use a ring of more than 9 cells.

```
import math
R = 6371000

def haversine(la1, lo1, la2, lo2):
    f1, f2 = math.radians(la1), math.radians(la2)
    a = (math.sin((f2 - f1) / 2) ** 2 + math.cos(f1) * math.cos(f2)
         * math.sin(math.radians(lo2 - lo1) / 2) ** 2)
    return 2 * R * math.asin(math.sqrt(a))

def equirect(la1, lo1, la2, lo2):
    dlon = (lo2 - lo1 + 540) % 360 - 180          # shortest way round
    x = math.radians(dlon) * math.cos(math.radians((la1 + la2) / 2))
    return R * math.hypot(x, math.radians(la2 - la1))

def destination(lat, km, bearing=45):             # point km away, on the sphere
    p, d, b = math.radians(lat), km * 1000 / R, math.radians(bearing)
    p2 = math.asin(math.sin(p) * math.cos(d) + math.cos(p) * math.sin(d) * math.cos(b))
    l2 = math.atan2(math.sin(b) * math.sin(d) * math.cos(p),
                    math.cos(d) - math.sin(p) * math.sin(p2))
    return math.degrees(p2), math.degrees(l2)

if __name__ == "__main__":      # importing this file prints nothing
    for lat in (0, 48.86, 70, 80, 89):
        errs = []
        for km in (10, 100, 1000):
            la2, lo2 = destination(lat, km)
            h, e = haversine(lat, 0, la2, lo2), equirect(lat, 0, la2, lo2)
            errs.append(f"{km} km: {100 * (e - h) / h:+.4f}%")
        print(f"lat {lat:5}", "  ".join(errs))
    print(round(equirect(89.9, 0, 89.9, 180)), "vs", round(haversine(89.9, 0, 89.9, 180)))
```
*Save as flatdist.py; the SQLite lab imports it. Equirectangular approximation (x = longitude gap times cos of the mean latitude, then Pythagoras) against haversine. Output is shown in the figure below; the last line is 34,933 m vs 22,239 m for two points across the North Pole.*

**Animation: Equirectangular error vs haversine, by latitude**
1. Points 10 km apart (45 degree bearing): the flat approximation is within 0.0003% up to 80 degrees and 0.037% at 89.
2. 100 km apart: still under 0.04% up to 80 degrees, but 5.5% at 89, where the cosine changes fast across the pair.
3. 1,000 km apart: 0.03%, 0.20%, 1.2%, 5.5% and 43%. Across the pole it fails outright (34,933 m for a 22,239 m gap).

> **tip:** So for ranking nearby candidates away from the poles, the equirectangular shortcut (one cosine per query, no other trigonometry) is accurate to a few parts per million for points within about 10 km. Keep haversine, or the spheroid, for the final answer, and anything near a pole.

The same lab with H3 swaps `encode` for `latLngToCell` and `neighbors` for `gridDisk(cell, 1)` (the cell and its 6 neighbors), with a resolution whose edge length (center to corner) is at least r: a query point on a corner of its cell is only one edge length from the outside of the 7-cell disk. For 500 m, resolution 8 (average edge 0.53 km, area 0.74 square km) only just qualifies on average and its smaller cells do not, so use resolution 7 (average edge 1.41 km) or gridDisk(cell, 2) at resolution 8. Run that way on the same points (h3 version 4.5), all three settings found every match at all three latitudes. Resolution 8 with one ring read about 770 to 930 candidates per query, two rings about 2,100 to 2,500, and resolution 7 about 5,400 to 6,500. Resolution 8 with one ring missed nothing even though its cells there have edges of 435 to 522 m, because a miss needs a query near a cell corner and a match just past the disk; that is rare, not impossible, so use the safe settings when every match counts.

**Quiz:** Your service runs 2 km radius queries in Oslo (latitude 60) using a 9-cell geohash covering. Length 5 cells are 4.9 km tall; at the equator they are also 4.9 km wide. Is length 5 safe?
A. No: cells are taller than 2 km, so the circle may skip a row
B. No: geohash cannot be used north of 45 degrees
C. Yes: at 60 degrees they are about 2.4 km wide and 4.9 km tall, both at least 2 km
D. Yes, but only because 4.9 km is more than twice the radius

*Answer:* C. Yes: at 60 degrees they are about 2.4 km wide and 4.9 km tall, both at least 2 km. Width shrinks with cos(60) = 0.5, so length 5 cells are about 2.4 km wide there, still at least r = 2 km, and the height does not change. The safety rule from lesson 4 is that both sides at your latitude must be at least r; taller cells only cost extra candidates.

## Lesson 11: Lab: grid vs KD-tree vs STR R-tree, and Z-order vs Hilbert

The last lab puts three indexes side by side on the same points: a **uniform grid** (fixed 100 m cells, a dictionary from cell to points), a **KD-tree** built like Lucene's BKD tree (split at the median of the wider side until at most 32 points remain), and an **STR-packed R-tree** with 32 entries per node (lesson 7). Each holds 200,000 points in a 10 km square, first spread uniformly, then **clustered** (90% of points in 20 Gaussian clusters with a 150 m spread). Each query result is checked against SciPy's `cKDTree`, and we count points examined rather than time, because pure-Python timings say little about real engines.

```
def knn(self, p, k):            # Grid method; self.c = cell size (m)
    gx, gy = int(p[0] // self.c), int(p[1] // self.c)
    best, ring = [], 0
    while True:
        for i in range(gx - ring, gx + ring + 1):
            for j in range(gy - ring, gy + ring + 1):
                if max(abs(i - gx), abs(j - gy)) != ring:
                    continue            # only the new ring
                for idx in self.b.get((i, j), ()):
                    best.append((math.dist(p, self.p[idx]), idx))
        best = sorted(best)[:k]
        # distance from p to the outside of the searched block
        edge = min(p[0] - (gx - ring) * self.c, (gx + ring + 1) * self.c - p[0],
                   p[1] - (gy - ring) * self.c, (gy + ring + 1) * self.c - p[1])
        if len(best) == k and best[-1][0] <= edge:
            return best
        ring += 1
```
*The grid's KNN from the benchmark script: ring expansion with lesson 8's stopping rule, on planar coordinates in meters. The KD-tree and R-tree use best-first search with MINDIST.*

**Predict:** On the clustered points, which index examines the most points to answer a 100 m x 100 m box query, and why?

*Answer:* **The grid, by far:** 1,318 points examined for 346 matches, against 523 for the KD-tree and 651 for the R-tree. Its cells are fixed, so a cell in a cluster's core holds up to 982 points, and a query touching that cell must scan them all. The trees split where the data is, so dense areas get small leaves; the Elastic blog makes the same point about BKD trees adapting to density.

**Animation: Points examined per query (200,000 points)**
1. Uniform data, 100 x 100 m boxes (21 matches each on average): all three examine 80 to 100 points. When density is even, fixed cells are as good as adaptive ones.
2. Clustered data, same box size (346 matches on average): the grid examines 1,318 points, the KD-tree 523, the R-tree 651.
3. k = 10 nearest neighbors on uniform data: grid 166 points (its 100 m cells hold 20 each, and the rule needs a full extra ring), KD-tree 66, R-tree 77.
4. k = 10 on clustered data: the grid jumps to 1,122 points while both trees stay under 100 (61 and 98). Best-first search touches only leaves near the query, however dense.

Nodes visited tell the other half. For the clustered box query the KD-tree visited 85 nodes against the R-tree's 27 and the grid's 4 cells: a binary tree has many small inner nodes, while an R-tree node holds 32 entries. On disk, a node is a page read, which is why disk-based structures (R-trees, Lucene's block KD tree) use wide nodes or blocks of many points.

**Z-order vs Hilbert.** Lesson 5 claimed the Hilbert curve keeps neighbors closer in key order. We can measure what that buys an index: on a 1,024 x 1,024 grid, how many contiguous key ranges must be scanned to read every cell of a query square?

**Animation: Key ranges needed to read a square (300 random squares)**
1. Average number of separate key ranges. Hilbert needs about half as many as Z-order at every size: 7.8 vs 13.8, 32.3 vs 62.6, 97.5 vs 192.3.
2. Why: on Hilbert every pair of consecutive keys is adjacent on the grid, but on Z-order only half are, and one step in key order can jump 1,024 cells. Each jump inside a square starts a new range.

Finally, a real engine. SQLite ships an R*Tree module (named after Beckmann et al.'s design) as a virtual table. We load the same kind of 200,000 points around Paris, query the lesson 1 bounding box for 500 m around the Louvre, and refine with haversine.

```
import sqlite3, random, math
from flatdist import haversine              # the lab before
db = sqlite3.connect(":memory:")
db.execute("CREATE VIRTUAL TABLE pts USING rtree(id, minlat, maxlat, minlon, maxlon)")
random.seed(1)
rows = []
for i in range(1, 200_001):                 # 200,000 points around Paris
    lat, lon = 48.86 + random.uniform(-0.1, 0.1), 2.34 + random.uniform(-0.15, 0.15)
    rows.append((i, lat, lat, lon, lon))
db.executemany("INSERT INTO pts VALUES (?,?,?,?,?)", rows)

q, r = (48.861111, 2.336389), 500
dlat = math.degrees(r / 6371000)
dlon = math.degrees(math.asin(math.sin(r / 6371000) / math.cos(math.radians(q[0]))))
sql = ("SELECT id, minlat, minlon FROM pts WHERE maxlat >= ? AND minlat <= ?"
       " AND maxlon >= ? AND minlon <= ?")       # overlap test: safe with rounding
args = (q[0] - dlat, q[0] + dlat, q[1] - dlon, q[1] + dlon)
print(db.execute("EXPLAIN QUERY PLAN " + sql, args).fetchall()[0][3])
cand = db.execute(sql, args).fetchall()
hits = [c for c in cand if haversine(*q, c[1], c[2]) <= r]
brute = sum(haversine(*q, la, lo) <= r for _, la, _, lo, _ in rows)
print(len(cand), "candidates,", len(hits), "matches, brute force", brute)
```
*Output: SCAN pts VIRTUAL TABLE INDEX 2:D1B0D3B2 (the query plan uses the R*Tree), then 410 candidates, 324 matches, brute force 324. That is 21% false positives, as predicted in lesson 1, and no missed rows.*

> **warn:** SQLite's [R*Tree docs](https://www.sqlite.org/rtree.html) say coordinates are stored as 32-bit floats, rounded outward so boxes are never smaller than given. That is right for overlap queries like ours but can make a 'fully inside the query box' test miss entries on the edge, so query by overlap and let the exact test decide. The coordinates the R*Tree returns are rounded too (about 0.4 m at Paris), so a real table refines with exact coordinates kept in an ordinary table, joined by id.

**Quiz:** Your points are taxi pickups: very dense downtown, sparse in the suburbs. You need fast 10-nearest-taxi queries. Which index is the weakest choice, and why?
A. A uniform grid, because fixed cells hold huge numbers of points downtown, so each KNN query scans them all
B. An STR-packed R-tree, because bulk loading ignores density
C. A KD-tree, because it cannot do KNN
D. All three examine the same number of points

*Answer:* A. A uniform grid, because fixed cells hold huge numbers of points downtown, so each KNN query scans them all. In our clustered test the grid examined 1,122 points per 10-NN query, against 61 (KD-tree) and 98 (R-tree). STR does follow density (it sorts the actual points), and KD-trees answer KNN with best-first search. A grid only works if its cell size matches the local density, which one size cannot do everywhere.

**Quiz:** A key-value store sorts rows by a 2D cell key. Switching the key from Z-order to Hilbert order mostly reduces what?
A. The number of false positives inside each cell
B. The size of each key in bytes
C. The number of points stored per cell
D. The number of separate key-range scans a box query needs

*Answer:* D. The number of separate key-range scans a box query needs. The cells and their contents are identical; only their order changes. Hilbert order keeps more of a query box contiguous, so it needed about half as many ranges in our test. Key size is the same, and false positives depend on cell size, not order.

## Sources

- [Movable Type: haversine distance and spherical-model accuracy](https://www.movable-type.co.uk/scripts/latlong.html)
- [Geohash (history, alphabet, edge cases)](https://en.wikipedia.org/wiki/Geohash)
- [Elasticsearch: geohash grid aggregation (cell dimensions table)](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-geohashgrid-aggregation.html)
- [Elasticsearch: geo-distance query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-geo-distance-query.html)
- [S2 Geometry: S2 cell hierarchy and the S2 curve](http://s2geometry.io/devguide/s2cell_hierarchy)
- [S2 Geometry: cell statistics by level](http://s2geometry.io/resources/s2cell_statistics)
- [H3: overview of the indexing system](https://h3geo.org/docs/core-library/overview/)
- [H3: tables of cell statistics across resolutions](https://h3geo.org/docs/core-library/restable/)
- [Guttman, R-Trees: A Dynamic Index Structure for Spatial Searching (SIGMOD 1984)](https://postgis.net/docs/support/rtree.pdf)
- [PostGIS: ST_DWithin](https://postgis.net/docs/ST_DWithin.html)
- [PostGIS workshop: spatial indexing](https://postgis.net/workshops/postgis-intro/indexing.html)
- [Elastic blog: multi-dimensional points (block k-d trees) in Lucene](https://www.elastic.co/blog/lucene-points-6-0)
- [PostGIS workshop: projecting data (SRIDs, ST_Transform)](https://postgis.net/workshops/postgis-intro/projection.html)
- [PostGIS workshop: geography (geometry vs geography, LAX to CDG)](https://postgis.net/workshops/postgis-intro/geography.html)
- [Mercator projection (scale factor sec phi)](https://en.wikipedia.org/wiki/Mercator_projection)
- [Matuschek: bounding coordinates for a radius on a sphere](http://janmatuschek.de/LatitudeLongitudeBoundingCoordinates)
- [Beckmann, Kriegel, Schneider, Seeger: The R*-tree (SIGMOD 1990)](https://infolab.usc.edu/csci599/Fall2001/paper/rstar-tree.pdf)
- [Leutenegger, Edgington, Lopez: STR, a simple and efficient algorithm for R-tree packing (ICASE 97-14)](https://www.cs.odu.edu/~mln/ltrs-pdfs/icase-1997-14.pdf)
- [Hjaltason and Samet: Ranking in spatial databases (SSD 1995)](https://www.cs.umd.edu/~hjs/pubs/incnear.pdf)
- [PostGIS: the <-> KNN distance operator](https://postgis.net/docs/geometry_distance_knn.html)
- [PostGIS workshop: nearest-neighbour searching](https://postgis.net/workshops/postgis-intro/knn.html)
- [PostGIS workshop: spatial joins](https://postgis.net/workshops/postgis-intro/joins.html)
- [H3: region functions (polygonToCells)](https://h3geo.org/docs/api/regions/)
- [S2: S2RegionCoverer header (options, area-ratio table)](https://github.com/google/s2geometry/blob/master/src/s2/s2region_coverer.h)
