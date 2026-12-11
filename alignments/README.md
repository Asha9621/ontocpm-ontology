# OntoCPM alignment files (v2, proposed)

Six preliminary alignment files that relate OntoCPM (Core, Data, Process,
Product, Resource, Schedule) to external vocabularies. They are proposed
post-study interoperability alignments, not outputs evaluated in the thesis.
OntoCPM itself is not modified: each file is a separate bridging ontology.

| File | Target | Kind of alignment |
| --- | --- | --- |
| ontocpm-align-prov.ttl | W3C PROV-O | Logical (subClassOf / subPropertyOf) plus mapping annotations |
| ontocpm-align-dcat.ttl | W3C DCAT 3 | Logical for Dataset and Linkset, annotations otherwise |
| ontocpm-align-bfo.ttl | BFO 2020 (ISO/IEC 21838-2) and IAO | Logical, with mixed-category classes left unmapped |
| ontocpm-align-dicon.ttl | DiCon 0.5 | Logical plus annotations |
| ontocpm-align-dtc.ttl | DTC (TUM, 2023-11 release) | Logical plus annotations |
| ontocpm-align-ifcowl.ttl | ifcOWL IFC4 ADD2 TC1 | Annotations and documented ETL paths only |

The package has three parts:

- **110 logical alignment axioms**, all `rdfs:subClassOf` or
  `rdfs:subPropertyOf` (no equivalence is asserted). These affect reasoning.
- **105 non-entailing correspondences** (45 close, 57 related, 3 broad), recorded
  where a direct axiom was considered but judged too strong, insufficiently
  established, or unable to represent the structural difference. They are
  SSSOM-inspired but are not an SSSOM mapping set.
- **Transformation specifications**: ETL paths in comments, mainly for ifcOWL,
  where a relationship passes through an intermediate object.

None of these files was loaded in the case-study run, so none of them affects
the reported results.

## BOT and BEO reuse in the OntoCPM Product module

These axioms are part of OntoCPM itself, not of the alignment files. The
current Product.ttl declares:

- `BuildingElement owl:equivalentClass beo:BuildingElement ; rdfs:subClassOf bot:Element .`
- `SpatialElement owl:equivalentClass bot:Zone .`
- `hasComponent rdfs:subPropertyOf bot:hasSubElement .`

An older copy of Product.ttl (in the Demo_2 package, February 2026) still
declares BuildingElement equivalent to bot:Element and hasComponent
equivalent to bot:hasSubElement. Make sure every published or appended copy
is the current version. Neither difference alters a case-study result: all
3,505 elements in `urn:graph:abox:product` are explicitly typed as OntoCPM
BuildingElement, bot:Element and a BEO class, the rules read that asserted
type, and the run contains no hasComponent or bot:hasSubElement triples.

## Principles

1. **Subclass, not equivalence.** `rdfs:subClassOf` / `rdfs:subPropertyOf` only
   where the OntoCPM term is narrower and domains and ranges fit. No
   `owl:equivalentClass` is asserted.
2. **Annotation matches where meaning only overlaps.** `align:closeMatch`,
   `align:broadMatch` and `align:relatedMatch` are local annotation properties
   with the intended meaning of the SKOS mapping properties. SKOS itself is not
   used here, because SKOS defines its mapping properties as object properties
   between concepts, which would clash in OWL 2 DL.
3. **No retyping through domains.** Where an external property's domain would
   retype OntoCPM individuals, only an annotation match is used. Under OWL 2 RL
   (GraphDB), `rdfs:domain` infers types; it does not validate.
4. **Matches link like with like** (class to class, property to property,
   individual to individual). Where an OntoCPM property corresponds to an
   objectified IFC relationship or to a DiCon class, the correspondence is
   documented as a transformation (ETL) path in comments, not asserted.

## Checks performed (4 November 2026)

- All files parse (rdflib).
- HermiT (via owlready2), TBox level: each logical file together with the six
  OntoCPM modules is consistent with 0 unsatisfiable classes; BFO checked with
  bfo-iso-2020.owl loaded, DiCon with its five 0.5 module files loaded, and all
  logical files together with BFO and DiCon loaded.
- Terms verified against the source files: DiCon 0.5 module files, BFO 2020,
  and the DTC ontology.ttl. PROV-O, DCAT and ifcOWL terms follow the published
  naming conventions but were not loaded here.

Full semantic validation requires loading the exact published versions of every
target ontology and testing representative exchange data. Declaring external
terms locally lets a reasoner accept them, but it cannot detect a nonexistent
IRI, a wrong property type or an incompatible external domain.
