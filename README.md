## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Relation Ontology · Independent study guide

[Explore Relation Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#relation-ontology) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/ro/) · [Publisher resource](https://github.com/oborel/obo-relations) · [Official documentation](https://oborel.github.io/obo-relations/)

v2026-09-04 · 2026-09-07 · OBO Relations. Search the properties to inspect relation declarations and their domain and range. [Publisher download](https://raw.githubusercontent.com/oborel/obo-relations/v2026-09-04/ro.owl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Relation Ontology (RO) architecture: structure and place, processes and time, life and similarity"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/obo-relations/"><img src="https://raw.githubusercontent.com/thompson-axiomata/obo-relations/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Relation Ontology, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/obo-relations/) · 18 classes, 749 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/ro.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/ro> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/ro/> |
| **License** | [CC0 1.0](https://obofoundry.org/ontology/ro.html) |

RO supplies relations for biological modeling. Check the domain and range before using a relation between two entities.

```mermaid
flowchart LR
    A["Heart"] -->|"part of"| B["Circulatory system"]
    B -->|"has part"| C["Blood vessel"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [oborel/obo-relations](https://github.com/oborel/obo-relations) at [`00baebc0ed`](https://github.com/oborel/obo-relations/commit/00baebc0ed7088d0b1e86f997f5d509fee048193). The diagram, documentation and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/obo-relations/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=obo-relations">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=obo-relations">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=obo-relations">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=obo-relations">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=obo-relations">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=obo-relations">Book a call</a></p>

---

[![DOI](https://zenodo.org/badge/13996/oborel/obo-relations.svg)](https://zenodo.org/badge/latestdoi/13996/oborel/obo-relations)
[![Build Status](https://travis-ci.org/oborel/obo-relations.svg?branch=master)](https://travis-ci.org/oborel/obo-relations)

This is the project page for RO, the OBO Relations Ontology

# Summary

RO is a collection of relations intended primarily for standardization across ontologies in the [OBO Foundry](http://obofoundry.org) and wider OBO library. It incorporates [ROCore](https://github.com/oborel/obo-relations/wiki/ROCore) upper-level relations such as [part of](http://purl.obolibrary.org/obo/BFO_0000050) as well as biology-specific relationship types such as [develops from](http://purl.obolibrary.org/obo/RO_0002202).

## Documentation

 * [RO Guide](https://oborel.github.io/obo-relations/)
 * [Main RO site](https://oborel.github.io/)

## Download

This is the main PURL for the ontology:

 * http://purl.obolibrary.org/obo/ro.owl

For all download products, see the [RO OBO page](http://obofoundry.org/ontology/ro.html)

## Browse

Currently the optimal way to browse RO is to use Protege and inspect ro.owl

See the [list of relations on OntoBee](http://www.ontobee.org/browser/term.php?o=RO&iri=http://www.w3.org/2002/07/owl%23ObjectProperty&graph=http://purl.obolibrary.org/obo/merged/RO) -- note that sometimes OntoBee fails to display the full hierarchy

## How to cite

Please cite RO by its GitHub URL [https://github.com/oborel/obo-relations](https://github.com/oborel/obo-relations) or its Zenodo DOI, [DOI: 10.5281/zenodo.32899](https://zenodo.org/record/3955125#.X3vzkZOpFyo) .

## Mailing list

 * http://groups.google.com/group/obo-relations

## Requesting new relations

Use [the GitHub issue tracker](https://github.com/oborel/obo-relations/issues) and/or the obo-relations mailing list.

# How to contribute to RO and join the RO working group
Please see our page on [Contributing to RO](https://github.com/oborel/obo-relations/blob/master/CONTRIBUTING.md).
