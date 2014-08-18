### Mappings for batch conversion from CONTENTdm
[CDM2bag](https://github.com/OregonDigital/cdm2bag)
* Update appropriate mapping.yml file
* Define namespace prefixes for compact URLs 

```YAML
namespaces:
  rdf: "http://www.w3.org/1999/02/22-rdf-syntax-ns#"
  rdfs: "http://www.w3.org/2000/01/rdf-schema#"
  owl: "http://www.w3.org/2002/07/owl#"
  skos: "http://www.w3.org/2004/02/skos/core#"
  dct: "http://purl.org/dc/terms/"
  dce: "http://purl.org/dc/elements/1.1/"
  bibo: "http://purl.org/ontology/bibo/"
```

#### Mapping
* Start mappings `mappings:`
* Identify set to map with CISONICK for collection alias, then indent terms below the collection alias.

```YAML
 sheetmusic:
    title: dct:title
    creato: 
      method: lcnaf #dct:creator
    captio: oregon:captionTitle 
    other: dct:alternative
    composer: 
      method: lcnaf #marcrel:cmp
    catalo: SKIP 
```

* Make sure to use CISONICK for each element from desc.all file 
* Use Dublin Core as a base element set
* Use additional Linked Open Data (LOD) predicates
* Use additional established opaquenamespace/Oregon Digital terms (make sure terms are added to [Opaque Namespace](https://github.com/OregonDigital/opaque_ns)
* Don’t use Term - SKIP

#### Methods
* Use a method for cleaning up known data errors or mapping strings to URIs
* Define all methods in a comment (so that programmer knows intent of method)

```YAML
# METHODS:
#
# *xsd_date - converts date to yyyy-mm-dd format and serializes it as a literal of type xsd:date 
# *folkrights - separates rights statement from copyright holder for OAC rights
# *geographic - attempts to identify a geonames URI locations in field. Will strip "(Ore.)" from string before searching. 
```

* For each field in your mapping, add property in a comment next to the method for transformations

```YAML
    composer: 
      method: lcnaf #marcrel:cmp
```

#### Finalizing
* Use Oregon Digital Git best practices and make changes / additions on a branch, commit with helpful commit message, then push for merge
* Validate syntax before commit
