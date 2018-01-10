Maintainer-Guidelines



## Annotation Image
### SnpEff & SnpSift directory 
* /opt/snpeff/snpeff.jar
* /opt/snpeff/snpsift.jar
###  Databases for SnpEff 
*  /data/snpeff/GRCh37.75 
*  /data/snpeff/GRCh38.86  
*  /data/snpeff/GRCh38.p7.RefSeq
### Gemini directory 
* /opt/gemini/
### Resource for Gemini 
* /data/gemini/gemini_data/

### VEP directory 
* /opt/ensembl-vep
### Resource for VEP ( .VEP)  
* /data/vep/.vep  
ในนี้จะมี sub directory  
  * dbNSFP  
    * 2.9_X สำหรับ HG19
    * 3.4a สำหรับ HG38
  * dbscSNV
  * homo_sapiens_refseq  
    * 90_GRCh37  
    * 90_GRCh38
  * homo_sapiens 
    * 90_GRCh37  
    * 90_GRCh38
  * MaxEntScan  
  * Plugins 
    * all plugins from VEP

## Analytic Image
**Pricing for pre-build Hail on GCP**

> #มันเอาค่า manage(dataproc) คิดเเยก เเละไปรวมกับ GCE อีกที

GCE = คิดตาม rate เดิม  
dataproc(Cloud Dataproc charge) = # of vCPUs * hours * Cloud Dataproc price Total = GCE + dataproc  

**Note**
> ถ้าเราใช้ระยะยาวไม่เเน่อาจจะต้องวางเเผนสร้าง cluster ขึ้นมาเป็นของตัวเอง เพื่อไม่ต้องเสียค่า data proc เเละ จัดการ instance เเละเพิ่มลด tools ได้เองตัวที่ผมเลือกกคือ ambari ถือว่าสดวกมาก