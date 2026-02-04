\# Airbnb Triangle Closing Recommender



This script recommends Airbnb listings using a triangle-closing

network method based on co-review behavior.

The algorithm follows this pipeline:

Identify user listings
-Find all listings reviewed by the target user.

Find fellow travelers
-Identify other users who reviewed any of the same listings.

Close triangles
-Count which other listings those users reviewed.

Rank recommendations
-Listings are scored by how many mutual users connect to them.


\## How to Run



From the project root:



```bash
    #example data for cmd line
    #user id = '18085'
    #airbnb/seattle_reviews/reviews.csv'

python triangle_closing.py airbnb/seattle_reviews/reviews.csv 18085



