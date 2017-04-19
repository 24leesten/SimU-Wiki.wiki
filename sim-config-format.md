# Simulation Config Format

NOTE: **Not Finalized**  

```
{
  "uuid" : string,
  "preprocessing": boolean,
  "postprocessing": boolean,
  "save_data" : boolean,
  "cmd" : boolean,
  "params" : {
    param_name : {
	"type" : string,
	"flag" : string,
	"order": int
    },
    ...	
  },
  "pre_params" : {
    param_name : {
	"type" : string,
	"flag" : string,
	"order": int
    },
    ...	
  },
  "post_params" : {
    param_name : {
	"type" : string,
	"flag" : string,
	"order": int
    },
    ...	
  }
}
```
