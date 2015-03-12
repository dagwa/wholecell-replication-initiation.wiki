## M1: ATP DNAa activation (line 536)     
Form DnaA-1mer-ATPs.

### Inputs     
ATP     
DnaA       

### Outputs     
DnaA-1mer-ATP     

### Reactions     
DnaA + ATP -> DnaA-1mer-ATP

### Comments    
Check available ATP and DnaA molecules and activate as many as possible.

## M2: Inactivate free DnaA-ATP (line 560)    
Dissociate DnaA-Xmer-AXPs.    

### Inputs    
DnaA-2mer-ATP    
DnaA-3mer-ATP   
DnaA-4mer-ATP   
DnaA-5mer-ATP   
DnaA-6mer-ATP   
DnaA-7mer-ATP    
Water    

### Outputs    
H2O    
Pi    
H+    
DnaA-1mer-ADP    

### Reactions    
DnaA-Nmer-ATP + N H2O -> N DnaA-1mer-ADP + N Pi + N H+    

### Comments    
1. Select oligomers for dissociation    
2. Check if enough water is available    
3. If not, reduce number of oligomers to dissociate by random selection    
4. Dissociate oligomers completely 

## M3: Bind and polymerize DnaA ATP (line 584)    
Bind or/and polymerize DnaA-ATP at R-sites.     

### Inputs    
R1 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
R2 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
R3 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
R4 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
DnaA-1mer-ATP    

### Outputs
R1 - binding situation (free / **DnaA-Nmer-ATP bound** / DnaA-Nmer-ADP bound)   
R2 - binding situation (free / **DnaA-Nmer-ATP bound** / DnaA-Nmer-ADP bound)   
R3 - binding situation (free / **DnaA-Nmer-ATP bound** / DnaA-Nmer-ADP bound)   
R4 - binding situation (free / **DnaA-Nmer-ATP bound** / DnaA-Nmer-ADP bound)   

### Reactions    
Rx(free) + DnaA-1mer-ATP -> Rx(DnaA-1mer-ATP)    
Rx(DnaA-Nmer-ATP) + DnaA-1mer-ATP -> Rx(DnaA-(N+1)mer-ATP)

### Comments    
Stick to binding rules (check Supplements)    
 
## M4: Bind and polymerize DnaA ADP (line 640)    
Bind or/and polymerize DnaA-ADP at R-sites.     

### Inputs    
R1 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
R2 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
R3 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
R4 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
DnaA-1mer-ADP    

### Outputs
R1 - binding situation (free / DnaA-Nmer-ATP bound / **DnaA-Nmer-ADP bound**)   
R2 - binding situation (free / DnaA-Nmer-ATP bound / **DnaA-Nmer-ADP bound**)   
R3 - binding situation (free / DnaA-Nmer-ATP bound / **DnaA-Nmer-ADP bound**)   
R4 - binding situation (free / DnaA-Nmer-ATP bound / **DnaA-Nmer-ADP bound**)   

### Reactions    
Rx(free) + DnaA-1mer-ATP -> Rx(DnaA-1mer-ADP)    
Rx(DnaA-Nmer-ATP) + DnaA-1mer-ATP -> Rx(DnaA-(N+1)mer-ADP)

### Comments    
Stick to binding rules (check Supplements)  

## M5: Release DnaA-AxP (line 791)
Release DnaA-1mer-AxP from the chromosome.

### Inputs
R1 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
R2 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
R3 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
R4 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
Number of bound DnaA-1mer-ATP bound to whole chromosome (not R-sites)    
Number of bound DnaA-1mer-ADP bound to whole chromosome (not R-sites)       

### Outputs
R1 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
R2 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
R3 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
R4 - binding situation (free / DnaA-Nmer-ATP bound / DnaA-Nmer-ADP bound)    
Number of DnaA-1mer-ATP to be released from the chromosome (not R-sites)    
Number of DnaA-1mer-ADP to be released from the chromosome (not R-sites)    

### Reactions
Rx(DnaA-Nmer-ATP) -> Rx(DnaA-(N-1)mer-ATP + DnaA-1mer-ATP    
Rx(DnaA-Nmer-ADP) -> Rx(DnaA-(N-1)mer-ADP + DnaA-1mer-ADP    
i DnaA-1mer-ATP(chromosome) -> (i-x) DnaA-1mer-ATP(chromosome)    
j DnaA-1mer-ADP(chromosome) -> (j-y) DnaA-1mer-ADP(chromosome)    

### Comments
1. Stochastically release bound DnaA-AxP monomers.    
    The R-sites are protected, if they have the same polymer length bound to it. DnaA-ADPs bound at the         
    R-sites are not considered when defining the polymer length (R-sites).

## M6: Reactivate free DnaA from free DnaA-ADPs (line 858)

### Inputs    
ATP    
DnaA-1mer-ADP    
membrane mass    
cell volume    

### Outputs   
ATP   
ADP   
DnaA-1mer-ATP   
DnaA-1mer-ADP   

### Reactions
DnaA-1mer-ADP + ATP -> DnaA-1mer-ATP + ADP

### Comments
Deterministically reactivate free DnaA-ATP from free DnaA-ATP a rate
        "_numFreeDnaAADP * (k_Regen * membraneConc) / (K_Regen_P4 + membraneConc)_"