# Developer's Guide

## Glossary

**Georeferencing raster data/images** and
**remote-sensing image registration/image alignment**
are interchangeable terms.
A good overview is available
[by Jacqueline Le Moigne at Goddard.](https://core.ac.uk/reader/161999600)

**Feature-based remote-sensing image registration** uses computer vision
feature detection and matching to align images.

**Multi-modal remote-sensing (MMRS) image registration:**
Aligning geographic images taken with two different methods or instruments. 
[Zhang+2021](https://doi.org/10.3390/rs13245128) provide a good review.

[An exhaustive set of related code is found here.](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#image-registration)

## Current Status

### MMRS vs Sequential Georeferencing

MMRS image registration is challenging,
and we can anticipate it being especially challenging for night-vs-day images,
given the strong differences between the two.
Subsequently we implemented feature-based sequential georeferencing.
In feature-based sequential georeferencing we iteratively align images
based on features in overlapping images, 
using a set of manually-referenced images as a starting point.
This allows us to use humans to do the complicated process of MMRS
for a few images, and extrapolate from the results.
At the same time, much of the infrastructure for sequential georeferencing
is reusable for general-purpose MMRS.
This is good because, as it turns out,
sequential georeferencing has a limit on how accurate it can be.

### The Limits of Sequential Georeferencing

The main blocker to progress is the propagation of small errors in the
georeferencing process.
These include both small errors in the original human-referenced training data,
as well as errors in the feature-based automated georeferencing.

Why is this a problem?
Consider a perfectly-oriented image of a perfectly straight road.
Consider two points on the road on the left side of the image,
$\vec p_0$ and $\vec p_1$.
These two points are close to each other—the distance between them ($d_{01}$) is 
about the size of a feature in an image, $d_{01} \sim 10$ pixels.
On the opposite side of the image is another point on the road, $\vec p_2$.
Accordingly, the distance between $\vec p_0$ and $\vec p_2$ is about the size
of the image, $d_{02} \sim 1200$ pixels.

During geo-referencing we aim to produce an accurate estimate of all points.
We will refer to our geo-referenced estimates of $\vec p_i$ as $\vec g_i$.
In feature-based sequential georeferencing we match some features to an existing
referenced image, and then use the position of those "anchor" features
to estimate the position of other features.
In other words, in our example if we estimate $\vec g_0$ and $\vec g_1$ by
matching to an existing image then we can say that $\vec g_2$
is straight down the road.
In equation form,

$\vec g_2 = d_{02} \frac{\vec g_1 - \vec g_0}{\mid \vec g_1 - \vec g_0\mid}
= \frac{d_{02}}{d_{01}} (\vec g_1 - \vec g_0)$

This equation also holds for the original points,

$\vec p_2 = \frac{d_{02}}{d_{01}} (\vec p_1 - \vec p_0)$

The estimates of $\vec g_0$ and $\vec g_1$ have some error in them,
and accordingly our estimate of $\vec g_2$ will be off.
Let's presume we get $\vec g_0 = \vec p_0$ exactly, but make a mistake with
$\vec g_1$ being off by a small amount,
$\mid \vec g_1 - \vec p_1 \mid = \epsilon_1 \approx 1$ pixel.
We then estimate the error in $\vec g_2$ as

$\vec g_2 - \vec p_2 = \frac{d_{02}}{d_{01}} (\vec g_1 - \vec g_0) - 
\frac{d_{02}}{d_{01}} (\vec p_1 - \vec p_0)
= \frac{d_{02}}{d_{01}} (\vec g_1 - \vec p_1)$

$\mid \vec g_2 - \vec p_2 \mid
= \frac{d_{02}}{d_{01}} \mid \vec g_1 - \vec p_1 \mid$

$\epsilon_2 = \frac{d_{02}}{d_{01}} \epsilon_1
= \frac{1200 {\rm px}}{10 {\rm px}} \times 1 {\rm px} = 120 {\rm px}$

In NITELite images $1 {\rm px} \approx 5 {\rm m}$,
so a $1 {\rm px}$ error in the anchor points produces
a $\approx 0.5 {\rm km}$ error in the georeferences estimated
from the features!

## Alternatives

An alternative is if we used IMU pointings with high precision.
Challenges to assess in the analysis (assuming high precision IMU pointings):
- Curvature of the earth
- Highly-accurate locations of pixels relative to center of camera
    - Curvature
    - Camera shape
- Ensure time matchup between IMU and GPS is sufficient
- Identify the IMU data product we need
- Identify images anticipated to be inavlid, based on the camera angle



## Next Steps