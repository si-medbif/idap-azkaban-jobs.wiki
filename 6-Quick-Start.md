An example run  analysis with GATK pipeline 
### 1. Inputs 
* We store input file in google bucket , let's call [pilotwgs](https://console.cloud.google.com/storage/browser/pilotwgs?project=pilotwgs)
![inputs](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/Input%20%20GC-storage.JPG)

### 2. Run workflow
*  Select project (jobs)    
![select](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/select-gatk-example.JPG)

*  Execute it   
![execute](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/execute-flow-example.JPG)
### 3. Flow Parameters    
* Set parameters to this flow   
![config](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/config-gatk-example.JPG)

> Don't forget to config parameters before run [see more](https://github.com/si-medbif/idap-azkaban-jobs/wiki/1-Analysis-Workflow)
### 4. Results
* Wait until  shows success
![success](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/success-example.JPG)
 
* Finally results will be stored to google bucket  -> [pilotwgs_result](https://console.cloud.google.com/storage/browser/pilotwgs_result?project=pilotwgs)
![results](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/Output%20GC-storage.JPG)