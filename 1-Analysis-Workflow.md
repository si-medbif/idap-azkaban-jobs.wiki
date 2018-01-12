# Workflow

***

## GATK-VarintCalling	
Description: Germline   
Status: ✔️ Ready    
![Gatk](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/1-GATK.PNG)   

Input:  
Output:  

## GATK-Combine-Genotyping-VQSR-Filtering
Description:    
status: ❌ Not Ready  
Input:   
Output:   

## Mutect_Tumor	
Description: Call tumor only   
status: ✔️ Ready   
![Mutect](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/1-Mutect.PNG)   
Input:    
Output:   

## Mutect_Tumor_Normal
Description:  		
status: ❌ Not Ready    
Input:    
Output:     

## SpeedSeq_Align_Var	
Description: speedseq align + var
speedseq align converts paired-end FASTQ sequences to a duplicate-marked, sorted, indexed BAM file that can be processed with other SpeedSeq modules.Finally,  speedseq var run FreeBayes on BAM files.   
status: ✔️ Ready   
![Mutect](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/1-speedseq.PNG)     
Input:   fq.gzipped / .fq  / .fastq  
Output:   .vcf  

## VEP	
Description:	
Status: ❌ Not Ready   
Input:    
Output:    

## SnpEff
Description:      		
Status: ✔️ Ready     
![snpeff](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/1-snpeff.PNG)      
Input:     
Output:    

## Varscan_Tumor	
Description:      	  
Status: ⚠️ under construction       
Input:      
Output:   