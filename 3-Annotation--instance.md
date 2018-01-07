## Annotation  instance
Original image name =>  instance-annotation-master
### SYSTEM REQUIREMENTS
**MINIMUM:**  
      -OS: Linux (Debian , Ubuntu)   
      -Processor: 2+ Cores  
      -Memory: 8+ GB RAM  
      -Hard Drive: 100+ GB HD space  
      -Other Requirements:  

## What's Included
* **Snpeff**
* **Vep**
  * dbNSFP 
  * dbscSNV
* **Gemini** 

##    start up script 
   #!/bin/bash

   #system
   #sudo gsutil -m cp gs://pilotwgs/Tools/GenomeAnalysisTK-3.8-0.tar.bz2 /data/

   #*********** snpeff ***********
   # มี สาม database GRCh37.75  GRCh38.86  GRCh38.p7.RefSeq
    sudo gsutil -m cp -r gs://pilotwgs/Tools/snpeff/GRCh37.75/ /data/snpeff/

    #*********** vep ***************`
    #dbNSFP มี สอง file ใช้สำหรับคนละ  Version hg19 => 2_9	/ Grch38 => 3_4
    #sudo mkdir /data/vep/.vep/dbNSFP/
    sudo gsutil -m cp -r gs://pilotwgs/Tools/vep/.vep/dbNSFP/2_9hg19/2.9_x/ 	/data/vep/.vep/dbNSFP/

    #dbscSNV
    #sudo mkdir /data/vep/.vep/dbscSNV/
    sudo gsutil -m cp -r gs://pilotwgs/Tools/vep/.vep/dbscSNV/* 	/data/vep/.vep/dbscSNV/

    #homo_sapiens   มีสอง Version 90_GRCh38 90_GRCh37
    #sudo mkdir /data/vep/.vep/homo_sapiens/
    sudo gsutil -m cp -r gs://pilotwgs/Tools/vep/.vep/homo_sapiens/90_GRCh37/     /data/vep/.vep/homo_sapiens/

    #homo_sapiens_ref (RefSeq transcripts) มีสอง Version 90_GRCh38 90_GRCh37
    #sudo mkdir /data/vep/.vep/homo_sapiens_refseq/`
    sudo gsutil -m cp -r gs://pilotwgs/Tools/vep/.vep/homo_sapiens_refseq/90_GRCh37/ /data/vep/.vep/homo_sapiens_refseq/

    #MaxEntScan  
    #sudo mkdir /data/vep/.vep/MaxEntScan/
    sudo gsutil -m cp -r gs://pilotwgs/Tools/vep/.vep/MaxEntScan/ /data/vep/.vep/

    #Plugins 
    #sudo mkdir /data/vep/.vep/Plugins/
    sudo gsutil -m cp -r gs://pilotwgs/Tools/vep/.vep/Plugins/ /data/vep/.vep/
    
    #*********** gemini ***********

	#sudo mkdir /data/gemini/gemini_data/
	sudo gsutil -m cp -r gs://pilotwgs/Tools/gemini/gemini_data/ /data/gemini/

	#**** cheating ****
	sudo chmod 777 -R /data/

Caution
1. อย่าลืมใส่ label
2. ดู location ของ instance ให้ดี
3. Allow Fire wall rule 
4. Allow full access to all Cloud APIs
