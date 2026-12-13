# Who Holds the Sky Together? A Structural Audit of the Global Airline Network

A three-tier structural audit of the world airline route network (OpenFlights data) in Python and NetworkX. It asks three questions: **which airports hold the network together, where it is most fragile, and which airports play the same role.**

**Headline findings:**
- **Polycentric, not a star:** no airport dominates.
- **The geometric centre of the world's air network is Toronto,** not a mega-hub.
- **Closing Anchorage alone would strand 87 airports.**

📊 [Presentation slides (PDF)](docs/presentation.pdf) · 📓 [Analysis notebook](notebooks/openflights_structural_audit.ipynb)

## Dataset and graph

[OpenFlights](https://openflights.org/data.php) `routes.dat` (67,663 airline routes, June 2014 snapshot) and `airports.dat`.

- **Node** = airport, **edge** = at least one airline flies the pair, in either direction (undirected, unweighted, duplicates merged)
- Routes are joined on OpenFlights airport IDs; only airports listed in `airports.dat` are kept
- Analysis runs on the giant connected component: **3,188 airports, 18,833 links** (99.2% of airports, density 0.37%, mean degree 11.8, mean shortest path 3.96 hops, average clustering 0.49)

## Tier 1: Global centralization and graph centres

| Freeman centralization | Airline network | Random graph (same n, m) |
|---|---|---|
| Degree | 0.074 | 0.004 |
| Betweenness | 0.064 | 0.002 |
| Closeness | 0.310 | 0.062 |

- **Low in absolute terms, high relative to random:** far from a perfect star (1.0), but 18–26× a random graph for degree and betweenness. Power is concentrated in a *tier* of hubs, not one airport.
- **Each lens crowns a different airport:** Amsterdam has the most routes (248), Paris CDG is the top broker (betweenness), and Frankfurt is the closest to everything (closeness).
- **Anchorage is a broker, not a hub:** only 34 routes, but #3 in betweenness, because it is the only gateway between Alaska's bush airports and the rest of the world.
- **The graph centre is Toronto (YYZ):** it reaches every airport within 6 hops (the radius), yet ranks only 27th by number of routes. Diameter: 12 hops.

![Degree vs betweenness](images/degree_vs_betweenness.png)

## Tier 2: Local cohesion and failure bottlenecks

- **k-core decomposition:** the deepest shell is k = 31, with **93 airports, 86 of them in Europe** (internal density 0.53). JFK is the only airport from the Americas; ATL, ORD and PEK sit one shell out.
- **Cut-points:** **329 airports (10%)** are articulation points and **746 routes** are bridges. Only 67% of airports sit in the largest biconnected block.
- **Most damaging single closure:** Anchorage (87 airports stranded), then Papeete (26) and Bogotá (24).
- **Stress test:** robust to accidents, fragile to attacks.

| Airports closed | Random | Top degree first | Top betweenness first |
|---|---|---|---|
| 5% | 93% still connected | 77% | 59% |
| 10% | 86% | 14% | 27% |

![Stress test](images/stress_test.png)

## Tier 3: Functional roles via structural equivalence

- **Exact equivalence** (identical neighbour sets): **795 airports (25%)** fall into 224 equivalence classes, and 136 of those classes are spokes served by a single hub. The largest belong to Tokyo-Haneda and Bogotá (14 airports each) and Manila (13).
- **Approximate equivalence among the top 36 hubs** (cosine similarity of adjacency rows):
  - The most similar pairs are Dallas–Houston (0.77), Munich–Zurich (0.75) and Atlanta–Charlotte (0.74). These are rivals and backups for each other.
  - Average-linkage clustering recovers regional blocks: China, North America, Moscow and Europe/Gulf.

![Hub similarity](images/hub_similarity.png)

## How to run

```bash
git clone https://github.com/ariyanshetty-beep/openflights-network-analysis.git
cd openflights-network-analysis
pip install -r requirements.txt

mkdir -p data
curl -o data/airports.dat https://raw.githubusercontent.com/jpatokal/openflights/master/data/airports.dat
curl -o data/routes.dat   https://raw.githubusercontent.com/jpatokal/openflights/master/data/routes.dat

jupyter notebook notebooks/openflights_structural_audit.ipynb
```

The full notebook runs in a few minutes on a laptop (exact betweenness and all-pairs BFS on 3,188 nodes).

## Project structure

```
openflights-network-analysis/
├── notebooks/
│   └── openflights_structural_audit.ipynb   # all three tiers, with outputs
├── docs/
│   └── presentation.pdf                     # slides presenting the findings
├── images/                                  # figures used in this README
├── data/                                    # OpenFlights data goes here (not tracked by Git)
├── requirements.txt
└── README.md
```

## Limitations

- The route data is a 2014 snapshot.
- Routes are unweighted: no flight frequency or seat capacity.
- Direction is ignored.
- The stress test uses a static removal order (centralities are not recomputed after each closure).

## Author

**Ariyan Shetty** · B.Sc. Data Science and Applied Statistics, NMIMS Mumbai

Data © OpenFlights contributors, available under the Open Database License.
