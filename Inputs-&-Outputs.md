# Inputs
|                                              | Type   | Variable name | Cellular state  | Notes                                                                                            |
|----------------------------------------------|--------|---------------|-----------------|--------------------------------------------------------------------------------------------------|
| DnaA activation                              |        |               |                 |                                                                                                  |
|                                              | int    | DnaA_free     | Protein Monomer | Amount of free DnaA protein                                                                      |
|                                              | int    | ATP_free      | Metabolite      | Amount of available free ATP                                                                     |
|                                              | int    | DnaA-ATP_free | Protein Complex | Amount of free/unbound DnaA-ATP complexes                                                        |
| DnaA-ATP complex dissociation                |        |               |                 |                                                                                                  |
|                                              |        |               | Chromosome      | a lot of different information from Chromosome state                                             |
|                                              | int    | H2O           | Metabolite      | Amount of water                                                                                  |
|                                              | int    | H+            | Metabolite      | Amount of hydron                                                                                 |
|                                              | int    | Pi            | Metabolite      | Amount of phosphate                                                                              |
|                                              | int    | DnaA-ADP_free | Protein Complex | Amount of free DnaA-ADP complex                                                                  |
|                                              | ???    | ???           | ???             | here we supposed to trag DnaA-ATP, I don't know whether we track free and bound at the same time |
| Binding DnaA-ATO and DnaA-ADP                |        |               |                 |                                                                                                  |
|                                              |        |               | Chromosome      |                                                                                                  |
|                                              | double | V             | Geometry        | Volume of the cell                                                                               |
|                                              | int    | DnaA-ATP_free | Protein Complex | Amount of free DnaA-ATP complex                                                                  |
|                                              | int    | DnaA-ADP_free | Protein Complex | Amount of free DnaA-ADP complex                                                                  |
| Cooperativity                                |        |               |                 |                                                                                                  |
|                                              |        |               | Chromosome      |                                                                                                  |
| Displacing DnaA-ATP and DnaA-ADP             |        |               |                 |                                                                                                  |
|                                              |        |               | Chromosome      |                                                                                                  |
|                                              | int    | DnaA-ATP_free | Protein Complex | Amount of free DnaA-ATP complex                                                                  |
|                                              | int    | DnaA-ADP_free | Protein Complex | Amount of free DnaA-ADP complex                                                                  |
| Reactivation of DnaA-ADP to DnaA-ATP         |        |               |                 |                                                                                                  |
|                                              | int    | DnaA-ATP_free | Protein Complex | Amount of free DnaA-ATP complex                                                                  |
|                                              | int    | DnaA-ADP_free | Protein Complex | Amount of free DnaA-ADP complex                                                                  |
|                                              | double | mass_membrane | Mass            | Mass of cell membrane                                                                            |
|                                              | double | V             | Geometry        | Volume of cell                                                                                   |
| Replication-dependent bound DnaA-ATP release |        |               |                 |                                                                                                  |
|                                              |        |               | Chromosome      |                                                                                                  |
|                                              | int    | DnaA-ATP_free | Protein Complex | Amount of free DnaA-ATP complex                                                                  |




# Outputs
|                                              | Type   | Variable name | Cellular state  | Notes                                                |
|----------------------------------------------|--------|---------------|-----------------|------------------------------------------------------|
| DnaA activation                              |        |               |                 |                                                      |
|                                              | int    | DnaA_free     | Protein Monomer | Amount of free DnaA protein                          |
|                                              | int    | ATP_free      | Metabolite      | Amount of available free ATP                         |
|                                              | int    | DnaA-ATP_free | Protein Complex | Amount of free/unbound DnaA-ATP complexes            |
| DnaA-ATP complex dissociation                |        |               |                 |                                                      |
|                                              |        |               | Chromosome      | a lot of different information from Chromosome state |
|                                              | int    | H2O           | Metabolite      | Amount of water                                      |
|                                              | int    | H+            | Metabolite      | Amount of hydron                                     |
|                                              | int    | Pi            | Metabolite      | Amount of phosphate                                  |
|                                              | int    | DnaA-ADP_free | Protein Complex | Amount of free DnaA-ATP complex                      |
|                                              | ???    | ???           | ???             | ???                                                  |
| Binding DnaA-ATO and DnaA-ADP                |        |               |                 |                                                      |
|                                              |        |               | Chromosome      |                                                      |
|                                              | int    | DnaA-ATP_free | Protein Complex | Amount of free DnaA-ATP complex                      |
|                                              | int    | DnaA-ADP_free | Protein Complex | Amount of free DnaA-ADP complex                      |
| Cooperativity                                |        |               |                 |                                                      |
|                                              |        |               | Chromosome      |                                                      |
| Displacing DnaA-ATP and DnaA-ADP             |        |               |                 |                                                      |
|                                              |        |               | Chromosome      |                                                      |
|                                              | int    | DnaA-ATP_free | Protein Complex | Amount of free DnaA-ATP complex                      |
|                                              | int    | DnaA-ADP_free | Protein Complex | Amount of free DnaA-ADP complex                      |
| Reactivation of DnaA-ADP to DnaA-ATP         |        |               |                 |                                                      |
|                                              | int    | DnaA-ATP_free | Protein Complex | Amount of free DnaA-ATP complex                      |
|                                              | int    | DnaA-ADP_free | Protein Complex | Amount of free DnaA-ADP complex                      |
| Replication-dependent bound DnaA-ATP release |        |               |                 |                                                      |
|                                              |        |               | Chromosome      |                                                      |
|                                              | int    | DnaA-ATP_free | Protein Complex |                                                      |