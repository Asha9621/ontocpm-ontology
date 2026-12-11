# OntoCPM

An ontology for automated construction progress monitoring.

OntoCPM is a modular OWL 2 ontology that links BIM elements, construction schedules, site data and resources, so that progress can be inferred, checked and traced back to its evidence.

Documentation website: https://asha9621.github.io/ontocpm-ontology/

## Modules

| Module | Documentation | Turtle file |
| --- | --- | --- |
| Core | [core/](./core/index-en.html) | [core/ontology.ttl](./core/ontology.ttl) |
| Product | [product/](./product/index-en.html) | [product/ontology.ttl](./product/ontology.ttl) |
| Process | [process/](./process/index-en.html) | [process/ontology.ttl](./process/ontology.ttl) |
| Schedule | [schedule/](./schedule/index-en.html) | [schedule/ontology.ttl](./schedule/ontology.ttl) |
| Resource | [resource/](./resource/index-en.html) | [resource/ontology.ttl](./resource/ontology.ttl) |
| Data | [data/](./data/index-en.html) | [data/ontology.ttl](./data/ontology.ttl) |

The Core module imports the other five modules. The Product module reuses BOT and BEO.

Proposed alignments to PROV-O, DCAT, BFO, DiCon, DTC and ifcOWL are in [alignments/](./alignments/).

## How to cite

Palihakkara, A., Osorio-Sandoval, C., Tizani, W. and Fang, Z. (2026) *OntoCPM: an ontology for automated construction progress monitoring*, version 1.0.0. University of Nottingham.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See LICENSE.
