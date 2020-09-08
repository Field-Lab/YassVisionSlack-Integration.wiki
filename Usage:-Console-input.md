## Running the script

The script **run_yass_sort** is present both in Scriabin and Mahler, and it is executable and searchable. To see usage, open a terminal, type `run_yass_sort` and press Enter. It should print the structure and order of input arguments. The script takes one or multiple raw data sets that you want to spike sort. ***You don't need to specify the output path***. It will automatically store all outputs to the appropriate subdirectory under `Analysis` directory in server (read [Output](https://github.com/Field-Lab/YassVisionSlack-Integration/wiki/Usage%3A-Output) section for more details). 

The order of input arguments is as follows:

| Script name  | Path for raw data |  Species name | Whether to run Vision analysis after Yass | stimulus type | Path for xml file | Path for config-xml file | 
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| **run_yass_sort**  | **.../data/2050-01-01-0/data000/** | **mouse** or **rat** or **monkey** | **true** or **false** | **wn** for whitenoise data, **non-wn** for non-white noise data | **.../BW-12-1-0.48-11111-50x50-60.35.xml** or blank for non-white noise data | leave blank unless you want to change the length of temporal STA |  

❗ If **vision-analysis** field in the input command is set to **false**, then all subsequent fields in the input command for that particular run will be ignored, and no vision-specific files will be generated. ❗ 

### Command structure for Single run
Example terminal input for a white noise data 
```ruby 
run_yass_sort /Volumes/.../data/1905-01-01-0/data000/ mouse true wn /Volumes/.../lab/Development/xml-library/BW-15-2-0.48-11111-40x40-60.35.xml 
``` 
Example terminal input for a non-white noise data 
```ruby 
run_yass_sort /Volumes/.../data/1905-01-01-0/data000/ mouse true non-wn 
```

### Command structure for Serial runs (can be a combination of white noise and non-white noise data)
❗ Note: For serial runs ❗ 
* Type `run_yass_sort` only at the beginning .
* Always separate runs by a COMMA (**`,`**) not a semi-colon (**`;`**). Bash reads semicolon and comma differently.  

Example terminal input for 3 serial runs of white noise data, followed by non-white noise data, followed by white noise data
```ruby 
run_yass_sort /Volumes/.../data/1905-01-01-0/data000/ mouse true wn /Volumes/.../lab/Development/xml-library/BW-15-2-0.48-11111-40x40-60.35.xml , /Volumes/.../data/1905-01-01-0/data001/ mouse true non-wn , /Volumes/.../data/1905-01-01-0/data002/ mouse true wn /Volumes/.../lab/Development/xml-library/BW-10-1-0.48-11111-40x40-60.35.xml 
``` 
