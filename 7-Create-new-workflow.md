## How to create new workflow 
### A. Create workflow
Example from => [SpeedSeq_Align_Var](https://github.com/si-medbif/idap-azkaban-jobs/tree/master/SpeedSeq_Align_Var)    
We will create workflow like this    
![Speedseq](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/Speedseq-flow.JPG)   

1. Zeus_mkdir.job 
```
type=command
command= mkdir ${dir.output} 
```
2.Apollo_run_align.job
```
type=command
command= /opt/speedseq/bin/speedseq align -t ${num.thread} -T ${tmp.dir} -o ${dir.output}/${gs.output} -R ${libary.input} ${reference.input} ${fastq.input1} ${fastq.input2}
dependencies=Zeus_mkdir
```

3.Victoria_run_var.job
```
type=command
command= /opt/speedseq/bin/speedseq var  -t ${num.thread} -T ${tmp.dir} -o ${dir.output}/${gs.output} -w ${ceph18.annotations} ${reference.input} ${dir.output}/${gs.output}.bam
dependencies=Apollo_run_align
```
4.Bakerloo_copy_GCS.job
```
type=command
command= gsutil -m cp -r ${dir.output}/*  gs://pilotwgs_result/${gs.output}
dependencies=Victoria_run_var
```
5.SpeedSeqWorkflows.job
```
type=noop
dependencies=Bakerloo_copy_GCS
```

> ## More Resrouces
>   * ➜ [azkaban_examples](https://github.com/joeharris76/azkaban_examples)  recommended 👍   
>   * ➜ [creating-flows](http://azkaban.github.io/azkaban/docs/latest/#creating-flows)   
 

### B. Runtime Properties
By Default,you can see for job configurations  ➜ [job-configuration](http://azkaban.github.io/azkaban/docs/latest/#job-configuration)   
  

**What we do more about job properties**  
As you can see from our [repository](https://github.com/si-medbif/idap-azkaban-jobs/) , every job folder include two property files    
1. project.properties : [Example](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/GATK-VarintCalling/project.properties) (Fixed , cannot change  during runtime)   

``````
# shared.properties
reference.input = /mnt/speedSeq_data/RefGRch37/human_g1k_v37.fasta
ceph18.annotations = /opt/speedseq/annotations/ceph18.b37.include.2014-01-15.bed 

``````
    
2. global.properties :  [Example](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/GATK-VarintCalling/global.properties) (properties can be overridden during runtime)   

```
# global.properties
fastq.input1 = /mnt/speedSeq_data/SR03/SR03_ch9_1.fastq
fastq.input2 = /mnt/speedSeq_data/SR03/SR03_ch9_2.fastq
libary.input = "@RG\tID:SR03\tSM:SR03\tLB:lib1\tPL:ILLUMINA"
bam.input = /mnt/speedSeq_data/SR03_9-output/SR03_chr9.bam
num.thread = 2
dir.output = /mnt/speedSeq_data/SR03_9-output
gs.output = SR03_chr9
tmp.dir = /mnt/speedSeq_data/tmp/ 
```  

### C. Upload To Azkaban 
1. To upload the flow, all that is required is that all of your `.job` and any binaries that need to be executed are archived in a `.zip` file. 
2. Upload through the Azkaban UI. The flow will be validated for missing or cyclical dependencies.