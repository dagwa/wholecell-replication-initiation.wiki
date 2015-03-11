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

## M2: Inactivate free DnaA-ATP  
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
2b. If not, reduce number of oligomers to dissociate by random selection    
3. Dissociate oligomers completely     

