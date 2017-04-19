# From SAM to MEC
  
1B - control  
  
## HTML control: chr(1)  
&nbsp;&nbsp;&nbsp;&nbsp;4 Bytes - output length  
&nbsp;&nbsp;&nbsp;&nbsp;? Bytes - output string  
  
## File control: chr(2)  
&nbsp;&nbsp;&nbsp;&nbsp;1 Byte - mime type control  
&nbsp;&nbsp;&nbsp;&nbsp;4 Bytes - file name length  
&nbsp;&nbsp;&nbsp;&nbsp;? Bytes - file name (length specified by arg name bytes)  
&nbsp;&nbsp;&nbsp;&nbsp;4 Bytes - file length  
&nbsp;&nbsp;&nbsp;&nbsp;? Bytes - file data (length specified by arg bytes)  
  
## Img control: chr(3)  
&nbsp;&nbsp;&nbsp;&nbsp;1 Byte - mime type control  
&nbsp;&nbsp;&nbsp;&nbsp;4 Bytes - file name length  
&nbsp;&nbsp;&nbsp;&nbsp;? Bytes - file name (length specified by arg name bytes)  
&nbsp;&nbsp;&nbsp;&nbsp;4 Bytes - file length  
&nbsp;&nbsp;&nbsp;&nbsp;? Bytes - file data (length specified by arg bytes)  
  
## Done control: chr(4)  
  
## Error control: chr(5)  
&nbsp;&nbsp;&nbsp;&nbsp;4 Bytes - error length  
&nbsp;&nbsp;&nbsp;&nbsp;? Bytes - error string 