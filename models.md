# Models

### HashTest

| Name       | Field  | Attributes    | Desc |
|------------|--------|---------------|------|
| value      | Char   | max_length=50 |      |
| value_hash | Binary | db_index      |      |

### Package

| Name              | Field   | Attributes            | Desc                                                                           |
|-------------------|---------|-----------------------|--------------------------------------------------------------------------------|
| id                | UUID    | primary_key           | A unique identifier that for the Package                                       |
| label             | Char    | max_length =100       | The title of the Package                                                       |
| short_description | Char    | max_length=2000, null | Short description of the Package                                               |
| long_description  | Text    | null                  | A more in depth description of the Package and what is mean to tdo             |
| public            | Boolean | default=False         | Determines whether or not the Package will be scene by people without accounts |

### Parameter

| Name             | Field   | Attributes                   | Desc                                                                                                                                               |
|------------------|---------|------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| id               | serial  | primary_key                  | Unique identifier for the Parameter                                                                                                                |
| name             | char    | max_length=50                | The name of the Parameter                                                                                                                          |
| type             | char    | max_length=3, choices        | The type of the Parameter:<ul><li>INT (Integer)</li><li>STR (String)</li><li>FLT (Float)</li><li>FLE (File)</li><li>SCT (Select)</li><li>RDO (Radio)</li><li>CHK (Checkbox)</li></ul> |
| required         | boolean | default=False                | Tell if this is a required Parameter                                                                                                               |
| help             | char    | max_length=1000, null, blank | Give help as to what the Parameter is asking for                                                                                                   |
| display_order    | integer |                              | The order in which the Parameter will be displayed                                                                                                 |
| default_value    | char    | max_length=300, null, blank  | If there is a default value this would be it                                                                                                       |
| min_value        | double  | null                         | The minimum possible value                                                                                                                         |
| max_value        | double  | null                         | The maximum possible value                                                                                                                         |
| package_id       | UUID    | foreign_key                  | The UUID of the package that this Parameter belongs to                                                                                             |
| parent_option_id | integer | foreign_key                  |                                                                                                                                                    |
| label            | char    | max_length=50, null          | Label for the Parameter                                                                                                                            |
| step_value       | double  | null                         | This determines the intervals at which this Parameter's value can change                                                                           |
| file_accept      | char    | max_length=100, null         |    


### Option

| Name          | Field     | Attributes                     | Desc |
|---------------|-----------|--------------------------------|------|
| parameter     | Parameter | foreign_key, on_delete=Cascade |      |
| value         | char      | max_length=50                  |      |
| label         | char      | max_length=100                 |      |
| display_order | integer   |                                |      |
| is_default    | boolean   | default=False                  |      |

### Run
    
| Name                | Field        | Attributes                     | Desc                              |
|---------------------|--------------|--------------------------------|-----------------------------------|
| id                  | UUID         | primary_key                    | Unique Identifier                 |
| package             | Package      | foreign_key, on_delete=Cascade | Ties the Run to the Pavkage       |
| argument_hash       | binary       | db_index                       | Hash compare old runs against new |
| queue_time          | DateTime     | null                           | Time when queued                  |
| run_start_time      | DateTime     | null                           | Time when sent run                |
| run_end_time        | DateTime     | null                           | Time when ended                   |
| marked_for_deletion | boolean      | default=False                  | Marked to be destroyed            |
| error               | null boolean |                                |                                   |


### RunHTMLResult

| Name | Field | Attributes                                                        | Desc |
|------|-------|-------------------------------------------------------------------|------|
| run  | Run   | db_index, unique, OneToOne, on_delete=models.Cascade, primary_key |      |
| html | test  | blank                                                             |      |

### class RunArgument(models.Model):

| Name      | Field     | Attributes                    | Desc                                      |
|-----------|-----------|-------------------------------|-------------------------------------------|
| run       | Run       | foreign_key on_delete=Cascade | Run Associated with the RunArgument       |
| parameter | Parameter | foreign_key                   | Parameter associated with the RunArgument |
| value     | char      | max_length=300, blank, null   | The value                                 |
| temp_file | FileField | null, upload_to='runargs/'    |                                           |
| file_hash | binary    | null                          | The hash of the file                      |

### RunFile

| Name | Field   | Attributes       | Desc |
|------|---------|------------------|------|
| hash | binary  | db_index, unique |      |
| file | file    |                  |      |
| size | integer |                  |      |


### RunFileAssociation(models.Model):

| Name      | Field   | Attributes                    | Desc                                    |
|-----------|---------|-------------------------------|-----------------------------------------|
| run       | Run     | foreign_key on_delete=Cascade | Run Associated with the RunArgument     |
| run_file  | RunFile | foreign_key on_delete=Cascade | RunFile associated with the RunArgument |
| path      | char    | max_length=300                | Path for the file                       |
| mime_type | char    | max_length=100                |                                         |


### SAM

| Name       | Field              | Attributes         | Desc                              |
|------------|--------------------|--------------------|-----------------------------------|
| ip_address | general IP Address | general IP Address | IP of the remote SAM              |
| port       | integer            |                    | The port number of the remote SAM |
| max_jobs   | integer            |                    |                                   |

### SAMSupportedPackage

| Name    | Field   | Attributes                                                        | Desc |
|---------|---------|-------------------------------------------------------------------|------|
| sam     | Sam     | db_index, unique, OneToOne, on_delete=models.Cascade, primary_key |      |
| package | Package | blank, foreign_key                                                |      |