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
