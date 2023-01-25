# SPARQL

[Taxon query, click here.](https://yasgui.triply.cc/#)

```sparql
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT *
WHERE {
  VALUES ?name {
"Agapostemon texanus"^^xsd:string
"Agapostemon"^^xsd:string
 }
  ?taxon rdfs:label ?name .
}
LIMIT 1000
```

# Taxa

## Add your taxa here

"Agapostemon texanus"^^xsd:string
"Agapostemon"^^xsd:string
"Bombus vagans"^^xsd:string
"Chalepogenus caeruleus"^^xsd:string
"Chalepogenus calceolariae"^^xsd:string
"Chalepogenus clypeolatus"^^xsd:string
"Chalepogenus cocuccii"^^xsd:string
"Chalepogenus crassifasciatus"^^xsd:string
"Chalepogenus goeldianus"^^xsd:string
"Chalepogenus herbsti"^^xsd:string
"Chalepogenus Holmberg"^^xsd:string
"Chalepogenus luciane"^^xsd:string
"Chalepogenus muelleri"^^xsd:string
"Chalepogenus neffi"^^xsd:string
"Chalepogenus nigripes"^^xsd:string
"Chalepogenus parvus"^^xsd:string
"Chalepogenus perimelaena"^^xsd:string
"Chalepogenus rasmusseni"^^xsd:string
"Chalepogenus roitmani"^^xsd:string
"Chalepogenus rozeni"^^xsd:string
"Chalepogenus rufipes"^^xsd:string
"Chalepogenus subcaeruleus"^^xsd:string
"Chalepogenus unicolor"^^xsd:string
"Chalepogenus vogeli"^^xsd:string
"Tapinotaspis sabularum"^^xsd:string
"Onthophagus taurus"^^xsd:string
"Xenomerus ergenna"^^xsd:string
"Gryonoides brasiliensis"^^xsd:string
"Evania appendigaster"^^xsd:string
"Scarabaeus sacer"^^xsd:string 
"Scarabaeus radama"^^xsd:string 
"Phanaeus haroldi"^^xsd:string
"Onthophagus acuminatus"^^xsd:string
"Odontaeus armiger"^^xsd:string
"Bubas bison"^^xsd:string