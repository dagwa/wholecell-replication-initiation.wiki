# Inputs

|                               | Type | Variable name | Cellular state  | Notes                                                |
|-------------------------------|------|---------------|-----------------|------------------------------------------------------|
| DnaA activation               |      |               |                 |                                                      |
|                               | int  | DnaA_free     | Protein Monomer | Amount of free DnaA protein                          |
|                               | int  | ATP_free      | Metabolite      | Amount of available free ATP                         |
|                               | int  | DnaA-ATP_free | Protein Complex | Amount of free/unbound DnaA-ATP complexes            |
| DnaA-ATP complex dissociation |      |               |                 |                                                      |
|                               |      |               | Chromosome      | a lot of different information from Chromosome state |
|                               | int  | H2O           | Metabolite      | Amount of water                                      |
|                               | int  | H+            | Metabolite      | Amount of hydron                                     |
|                               | int  | Pi            | Metabolite      | Amount                                               |
|                               |      |               |                 |        