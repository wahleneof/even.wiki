Each obj has an io file for each env that it is a part of.  the corresponding env description file must be read before this file can be loaded.  
title obj_0_env1.io  
nio:<#> number of io lines  
nis:<#> number of input streams 
nos:<#> number of output streams
noi:<#> number of input neurs
noo:<#> number of output neurs
//pick i or o depending on whethers its input or output  
//neur_id is affected neur  
//stream_id is the corresponding stream id  
[i/o],stream_id,neur_id,neur_id,neur_id......