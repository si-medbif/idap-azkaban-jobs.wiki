## How to create new workflow 
### 1. Runtime Properties




### 2. Runtime Properties
By Default,you can see for job configurations  ➜ [job-configuration](http://azkaban.github.io/azkaban/docs/latest/#job-configuration)     

**What we do more about job properties**  
As you can see from our [repository](https://github.com/si-medbif/idap-azkaban-jobs/) , every job folder include two property files  
1. project.properties : [clearly understand](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/GATK-VarintCalling/project.properties) (Fixed , cannot change  during runtime)    
2. global.properties :  [clearly understand](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/GATK-VarintCalling/global.properties) (properties can be overridden during runtime)  


> ## More Resrouces
>   * ➜ [azkaban_examples](https://github.com/joeharris76/azkaban_examples)  recommended 👍   
>   * ➜ [creating-flows](http://azkaban.github.io/azkaban/docs/latest/#creating-flows)   
 

### 3. Upload To Azkaban 
To upload the flow, all that is required is that all of your `.job` and any binaries that need to be executed are archived in a `.zip` file. Through the Azkaban UI, you can then deploy your workflow. The flow will be validated for missing or cyclical dependencies.