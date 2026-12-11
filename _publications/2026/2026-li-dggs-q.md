---
title:          "DGGS-Q: A Multi-Agent Framework for Traceable Natural Language Querying over DGGS-Indexed Geospatial Data"
date:           2026-01-01
selected:       true
cover:          /assets/images/covers/cover_dggsq.jpg
category:       paper
pub:            "International Journal of Geographical Information Science"
pub_date:       "2026"
pub_post:       ", advance online publication."
abstract: "Natural language interfaces widen access to geospatial data, but their answers are rarely tied to explicit spatial units, and querying heterogeneous datasets requires grounding locations, resolving thematic classifications, and recovering from coverage mismatches. This paper presents DGGS-Q, a multi-agent framework that grounds natural language queries in the rHEALPix Discrete Global Grid System (DGGS). Each question specifies spatial, temporal, and thematic extents, locations resolve to cell identifiers, and spatial containment reduces to prefix matching, so aggregation, comparison, trend, and extremum queries become operations on cells. Specialized agents plan each query, replan when a step fails, and record the cells, SQL query, and validator verdict behind every answer. Evaluated on 137 benchmark queries over a peer-reviewed DGGS collection of methane emission datasets, DGGS-Q reached 96.3% single-turn task success, against 15.0% for a single agent with the same tools, and returned usable answers to all 10 dataset-mismatch queries. Locations and years were resolved almost without error, and every remaining single-turn error arose in mapping sector descriptions to a classification hierarchy. DGGS grounding makes natural language answers traceable to explicit spatial units, and aligning questions with classification hierarchies is the principal remaining challenge identified in the evaluation."
authors:
- "Li, M.E."
- "Liang, S.H.L."
links:
  DOI: https://doi.org/10.1080/13658816.2026.2772039
  PDF: /assets/pdf/papers/2026_IJGIS_Li_DGGSQTraceableNLQuerying_published.pdf
---
