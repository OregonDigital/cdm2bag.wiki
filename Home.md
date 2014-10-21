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
  foaf: "http://xmlns.com/foaf/0.1/"
  geo: "http://www.w3.org/2003/01/geo/wgs84_pos#"
  frbr: "http://iflastandards.info/ns/fr/frbr/frbrer/"
  mads: "http://www.loc.gov/mads/rdf/v1#"
  marcrel: "http://id.loc.gov/vocabulary/relators/"
  modsrdf: "http://www.loc.gov/standards/mods/modsrdf/v1/"
  premis: "http://www.loc.gov/premis/rdf/v1#"
  oregon: "http://opaquenamespace.org/ns/"
  vra: "http://www.loc.gov/standards/vracore/vocab/"
  aat: "http://vocab.getty.edu/resource/aat/"
  dwc: "http://rs.tdwg.org/dwc/terms/"
  exif: "http://www.w3.org/2003/12/exif/ns"
  holding: "http://purl.org/ontology/holding#"
  schema: "http://schema.org/"
  oad: "http://lod.xdams.org/reload/oad/"
  swpo: "http://sw-portal.deri.org/ontologies/swportal#"
  rdam: "http://rdaregistry.info/Elements/m/"
  rdaw: "http://rdaregistry.info/Elements/w/"
  rdae: "http://rdaregistry.info/Elements/e/"
  rdai: "http://rdaregistry.info/Elements/i/"
  rdaa: "http://rdaregistry.info/Elements/a/"
  archives: "http://data.archiveshub.ac.uk/def/"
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

#### Running the script
* Source image files can be stored in a location other than the metadata/COLLECTION folder, and the new path can be referenced with the command line parameter **--image-file-path**
* Source image files can be mapped to a different file name using a CSV file specified in the command line parameter **--image-file**.  The CSV file must have the columns in the format of old_file,new_file and have no heading.  The file is read in and a hash of old->new can then be used in the cleanup task to convert from the old filename to the new one.  See the herbarium_cleanup method in cleanup.rb for an example.
