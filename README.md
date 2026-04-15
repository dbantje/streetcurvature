# street-curvature

Code base used for my MSc Thesis "Characterization of street networks through effective curvature". The goal was to characterize street networks to improve mean-field theoretical models of ride-pooling systems (https://www.sciencedirect.com/science/article/pii/S0965856417316038).

Some features:

- interfacing with [OSMnx](https://github.com/gboeing/osmnx) to download real street networks
- generation of model graphs (Delaunay triangulations, Gabriel graphs, ...)
- overlaying meshes on street networks to calculate angular defects
- calculating volume growth curves from street networks
- routines for fitting waiting time distributions to volume growth curves
