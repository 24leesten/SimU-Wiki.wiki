# MEC to SAM
  
1 Bytes - control  
  
## Exec control: chr(1)  
&nbsp;&nbsp;&nbsp;&nbsp;16 Bytes - Sim UUID  
&nbsp;&nbsp;&nbsp;&nbsp;16 Bytes - Run UUID  
&nbsp;&nbsp;&nbsp;&nbsp;4 Bytes  - number of Arguments  
&nbsp;&nbsp;&nbsp;&nbsp;For number of args:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1B - Arg Type  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4B - Arg Name bytes (unsigned)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;?? - Arg Name (unsigned)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4B - Arg bytes	(unsigned)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;?? - Arg data (length specified by arg bytes)  
  
## Stop control: chr(2)  
&nbsp;&nbsp;&nbsp;&nbsp;16 Bytes - Sim UUID  
&nbsp;&nbsp;&nbsp;&nbsp;16 Bytes - Run UUID  
  
## Add sim control: chr(3)  
&nbsp;&nbsp;&nbsp;&nbsp;Not Yet Implemented
  
## Remove sim control: chr(4)  
&nbsp;&nbsp;&nbsp;&nbsp;Not Yet Implemented