## Variant Caller instance 

Original image name =>  instance-variantcaller-master
### SYSTEM REQUIREMENTS
**MINIMUM:**  
      -OS: Linux (Debian , Ubuntu)   
      -Processor: 4+ Cores  
      -Memory: 16+ GB RAM  
      -Hard Drive: 100+ GB HD space  
      -Other Requirements:  

## What's Included
* Gatk
* Mutect
* Bwa
* Samtoosl
* Picard
* SpeedSeq


## About Tools
This section describes how we install each tools and mention some keynotes, if your want to ssh to the instance and execute annotation process manually. 
 
## 1. GATK & pipeline
Full Document => [official link](https://software.broadinstitute.org/gatk/)  
Best practice => [see](https://software.broadinstitute.org/gatk/best-practices/bp_3step.php?case=GermShortWGS)  
**Note**  
> Note that indel realignment is no longer necessary for variant discovery if you plan to use a variant caller that performs a haplotype assembly step, such as HaplotypeCaller or MuTect2. However it is still required when using legacy callers such as UnifiedGenotyper or the original MuTect.

**1.1. Recommended sets of known sites per tool **
Summary table  

| Tool | DBSNP129 | DVSNP>132 | Mills_indels | 1KG_indels | HapMap | Omni |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| RealignerTargetCreator |  |  | X | X |  | 
| IndelRealigner |  |  | X | X |  | 
| BaseRecalibrator |  | X | X | X |  | 
| (UnifiedGenotyper/ HaplotypeCaller) |  | X |  |  |  | 
| VariantRecalibrator |  | X | X |  | X | X
| VariantEval | X |  |  |  |  | 


## 2. Mutect
See full documents => [official link](http://archive.broadinstitute.org/cancer/cga/mutect)  

**2.1 Installation**   
See => [download link](http://archive.broadinstitute.org/cancer/cga/mutect_download)  

**2.2 How to run / interpret**  
See  => [official link](http://archive.broadinstitute.org/cancer/cga/mutect_run)    

## 3. Bwa
See full documents => [official link](http://bio-bwa.sourceforge.net/index.shtml)  

**3.1 Installation**  
See => [download link](https://sourceforge.net/projects/bio-bwa/files/)  

**3.2 How to run / interpret**   
See  => [official link](http://archive.broadinstitute.org/cancer/cga/mutect_run)    

### 4. Samtoosl  
See full documents => [official link](http://samtools.sourceforge.net/)  

**4.1 Installation**  
See => [download link](http://www.htslib.org/download/)   

**4.2 How to run / interpret**   
See  => [official link](http://www.htslib.org/doc/#manual-pages)    


### 5. Picard
See full documents => [official link](http://broadinstitute.github.io/picard/)  

**5.1 Installation**  
See => [download link](https://github.com/broadinstitute/picard/releases/tag/2.17.2)   

**5.2 How to run / interpret**   
See  => [official link](http://broadinstitute.github.io/picard/)    
**Use Picard Tools**  
The tools, which are all listed further below, are invoked as follows:  
```java
java jvm-args -jar picard.jar PicardToolName OPTION1=value1 OPTION2=value2...
```


### 6. SpeedSeq
See full documents => [official link](https://github.com/hall-lab/speedseq)  

**6.1 Installation**  
See => [official link](https://github.com/hall-lab/speedseq#installation)   

**6.2 How to run / interpret**   
See  => [official link](https://github.com/hall-lab/speedseq#usage)    

**6.2 Example Workflow**  
See  => [official link](https://github.com/hall-lab/speedseq#example-workflows)  


***
##    Startup Script 
```bash
#!/bin/bash

#system
sudo apt-get update

#*********** Refernces ***********
#  Refernce versions=> GRCh37 GRCh38 hg38 hg19
sudo gsutil -m cp -r gs://pilotwgs/Tools/References/GRCh37/* /data/references/GRCh37/

#*********** GATK + Mutect Bundel ***************
#		versions => GRCh37 GRCh38 hg38 hg19
sudo gsutil -m cp -r gs:///pilotwgs/Tools/GATK/GRCh37/* /data/gatk_mutect_bundle/GRCh37/

```
