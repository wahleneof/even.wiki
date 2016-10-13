stored in nvar array

non: number of neurs (rows)  
nv: number of vars (cols)  
minimum 6 cols:  
col0: stim  
col1: thresh  : when negative neur must be inhibed a certian amount  
col2: fire strength : any value - negative is inhib neur, positive is stim neur  
col3: neur type  >0  
col4: output env_id  >0  
col5: output stream_id  >0  
col6: fire depreciation - (used to modify how strong the output stim is in respect to current vars) - typical behav is to multiply this by current stim to get fire strength. >0  



