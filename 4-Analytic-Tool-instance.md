## Analytic Tool instance 

Original image name =>  -
### SYSTEM REQUIREMENTS
**MINIMUM:**  
      -OS: Linux (Debian , Ubuntu)   
      -Processor: 2+ Cores  
      -Memory: 8+ GB RAM  
      -Hard Drive: 30+ GB HD space  
      -Other Requirements:  

## What's Included
* Hail



## About Tools
This section describes how we install each tools and mention some keynotes, if your want to ssh to the instance and execute annotation process manually. 
 
## 1. Hail
Full Document => [official link](https://hail.is/docs/stable/index.html)  



**1.1 Installation**   
See => [download link](https://hail.is/docs/stable/getting_started.html#running-hail-locally)  
Docker  
 * => [Jupyter [Recommend] ](https://github.com/shusson/docker-jupyter-hail)  
 * => [CLI interface](https://github.com/shusson/docker-hail)  

**1.2 Tutorial**  
See  => [official link](https://hail.is/docs/stable/tutorials-landing.html)   


## Pre-build Hail on GCP (Optional)

Hail with Jupyter notebooks on the Google Cloud Platform  
Document Ver: 0.1  
Reference   
Doc => http://discuss.hail.is/t/using-hail-on-the-google-cloud-platform/  
Hail + jupyer => http://discuss.hail.is/t/using-hail-with-jupyter-notebooks-on-google-cloud/196   
DataPrco pricing: https://cloud.google.com/dataproc/pricing#pricing_example   
GCE pricing: https://cloud.google.com/compute/pricing   

### **Hail Only**
cluster installation ใช้ [cloudtools](https://github.com/Nealelab/cloudtools)  
> Don't forget ` pip install cloudtools`

```
gcloud dataproc clusters create hail-test #ถ้าตั้งชื่อ cluster อะไรให้ใช้ชื่อนั้นในการ submit job
  --zone asia-southeast1-b 
  --master-machine-type n1-highmem-8 
  --master-boot-disk-size 100 
  --num-workers 2 
  --worker-machine-type n1-highmem-8 
  --worker-boot-disk-size 75 
  --num-worker-local-ssds 1 
  --num-preemptible-workers 4 
  --image-version 1.1 
  --project pilotwgs  
  --properties "spark:spark.driver.extraJavaOptions=-Xss4M,spark:spark.executor.extraJavaOptions=-Xss4M,spark:spark.driver.memory=45g,spark:spark.driver.maxResultSize=30g,spark:spark.task.maxFailures=20,spark:spark.kryoserializer.buffer.max=1g,hdfs:dfs.replication=1" 
  --initialization-actions gs://hail-common/hail-init.sh
```
**List cluster**   
`gcloud dataproc clusters list`

**Running a Hail job**
**Finding the Hail files on the cloud**  
1. ดูข้อมูล version ของ hail-spark.jar 
```
gsutil cp gs://hail-common/builds/0.1/latest-hash-spark-2.0.2.txt .
cat latest-hash-spark-2.0.2.txt 
# $HASH= ace8667d17e6

```
> เดี่ยวต้องใช้เลข hash value $HASH ในการ point 
* The Hail jar: gs://hail-common/builds/0.1/jars/hail-0.1-$HASH-Spark-2.1.0.jar
* The Hail python lib: gs://hail-common/builds/0.1/python/hail-0.1-$HASH.zip

**Submitting a Hail job  **  
ตัวอย่างสร้าง python script  myhailscript.py  

```python
#ตั้งชื่อว่า myhailscript.py
from hail import *
hc = HailContext()
hc.read('gs://mybucket/myvds.vds').count()
```
หลังจากนั้น submit command  
```
gcloud dataproc jobs submit pyspark   --cluster=hail-cluster --files=gs://hail-common/builds/0.1/jars/hail-0.1-ace8667d17e6-Spark-2.0.2.jar   --py-files=gs://hail-common/builds/0.1/python/hail-0.1-ace8667d17e6.zip   --properties="spark.driver.extraClassPath=./hail-0.1-ace8667d17e6-Spark-2.0.2.jar,spark.executor.extraClassPath=./hail-0.1-ace8667d17e6-Spark-2.0.2.jar"   myhailscript.py
```
> **Optional **  
> 1. A simple hail submission script that submits job using the latest version of Hail with minimal effort (usage: pyhail-submit <cluster> <py-files> ) can be downloaded at gs://hail-common/pyhail-submit.
> 2. In addition, a newer /more complete python script to start hail jobs can be downloaded at` gs://hail-common/pyhail.py.`            

Usage:  
```
pyhail --help
usage: pyhail [-h] [--script SCRIPT] [--inline INLINE] --cluster CLUSTER
              [--jar JAR] [--pyhail PYHAIL] [--add_scripts ADD_SCRIPTS]

optional arguments:
  -h, --help            show this help message and exit
  --script SCRIPT, --input SCRIPT, -i SCRIPT Script to run
  --inline INLINE       Inline script to run
  --cluster CLUSTER     Which cluster to run on
  --jar JAR             Jar file to use
  --pyhail PYHAIL       Pyhail zip file to use
  --add_scripts ADD_SCRIPTS Comma-separated list of additional python scripts to add.
```  

### **Jupyter + Hail**  
Start up a cluster   

   To start a Google Dataproc cluster with  Jupyter Notebook installed and configured for use with Hail, use the gs://hail-common/init_notebook.py initialization script while starting the cluster.   
```  
gcloud dataproc clusters create hail-test
  --zone asia-southeast1-b 
  --master-machine-type n1-highmem-8 
  --master-boot-disk-size 100 
  --num-workers 2 
  --worker-machine-type n1-highmem-8 
  --worker-boot-disk-size 75 
  --num-worker-local-ssds 1 
  --num-preemptible-workers 4 
  --image-version 1.1 
  --project pilotwgs 
  --properties "spark:spark.driver.extraJavaOptions=-Xss4M,spark:spark.executor.extraJavaOptions=-Xss4M,spark:spark.driver.memory=45g,spark:spark.driver.maxResultSize=30g,spark:spark.task.maxFailures=20,spark:spark.kryoserializer.buffer.max=1g,hdfs:dfs.replication=1" 
  --initialization-actions  gs://hail-common/init_notebook.py
```  

Connect to Jupyter Notebook    
1. Connect to Notebook => `cluster connect testcluster notebook` 
2.  [Cluster web interfaces](https://cloud.google.com/dataproc/docs/concepts/cluster-web-interfaces_
Full document => [cloudtools ](https://github.com/Nealelab/cloudtools)  

``` 
ใช้ในการเปืิด Cluster web interfaces and Jupyter
1. pip install cloudtools
2. cluster connect siriraj-cluster notebook --zone asia-southeast1-b
2. Cluster web interfaces ( Apache Hadoop , Apache Spark)
https://cloud.google.com/dataproc/docs/concepts/cluster-web-interfaces
Data Proc 
# มันสร้าง GCE เเล้ว build  data proc on top GCE อีกที
``` 

**Pricing**  
> #มันเอาค่า manage(dataproc) คิดเเยก เเละไปรวมกับ GCE อีกที    
* GCE = คิดตาม rate เดิม 
* dataproc(Cloud Dataproc charge) = # of vCPUs * hours * Cloud Dataproc price 
**Total =  GCE + dataproc**  


> ** Note**   
> ถ้าเราใช้ระยะยาวไม่เเน่อาจจะต้องวางเเผนสร้าง cluster ขึ้นมาเป็นของตัวเอง 
> เพื่อไม่ต้องเสียค่า data proc เเละ จัดการ instance เเละเพิ่มลด tools ได้เองตัวที่ผมเลือกกคือ ambari ถือว่าสดวกมาก


***
##    Startup Script 
```bash
#!/bin/bash

#system
sudo apt-get update

#none

```
