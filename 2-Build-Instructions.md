## A. Create Instance 
1. Login to google cloud console =>[Click Me](https://console.cloud.google.com/compute/instancesAdd?project=pilotwgs)   
Project=pilotwgs

2. Select VM instance menu and click "create instance"    
![create instance ](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/1.%20GC%20create%20instance.JPG)  

3. Config all fields     
![create instance ](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/2.%20GC%20config%20instance.JPG)   
4. Boot Disk    
Select boot image and adjust disk size    
![ Boot Disk  ](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/3.%20GC%20config%20instance.JPG)   
An example 
````
Name:instance-variantcaller-1
Zone: asia-southeast1-a
Firewall :
✔️ Allow HTTP traffic
    Allow HTTPS traffic
````
Note:
> 1. Don't forget to add [label](https://github.com/si-medbif/idap-azkaban-jobs/wiki/2-Build-Instructions/_edit#label-convention)
> 2. Selecting Machine Type see   
[1 Variantcaller ](https://github.com/si-medbif/idap-azkaban-jobs/wiki/3-Annotation--instance)  
[2 Annotation ](https://github.com/si-medbif/idap-azkaban-jobs/wiki/3-Annotation--instance)  
[3 Analytic Tools](https://github.com/si-medbif/idap-azkaban-jobs/wiki/3-Annotation--instance)   

5. Finally
Wait until new instance ready and you are good to go
![ finish ](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/4.%20GC%20finish.JPG)   


### Label Convention
![ Label   ](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/3.%20GC%20config%20instance%20add-label.JPG)   
**These are the key: value pair for GCE label.**  
We can add this during the instance creation from the console.  
*   creator: (So we know who create the instance)  
*   status: {testing, alpha, beta, production} -- the status of the server.   
*   region:  {asia-northeast1, asia-southeast1, asia-east1, ...}   
*   component: {database, analytic-tools , ....} 
*   state: {rama, siriraj, icbs} โครงการ หรือ โปรเจ็คย่อย
*   heath: {red, green, yellow} red = ERROR, Cannot launch |  yellow = Need Help (Tools)  | green = all fine

**Label keys and values must conform to the following restrictions:**
* Keys and values cannot be longer than 63 characters each.   
* Keys and values can only contain lowercase letters, numeric characters, underscores, and dashes. International  
  characters are allowed.   
* Label keys must start with a lowercase letter and international characters are allowed.   
* Label keys cannot be empty.   

Reference: https://cloud.google.com/compute/docs/labeling-resources 

***

## B. Setup Azkaban cluster 
**Both azkaban server and executor already installed  on  image.**
### **Azkaban Server**
 
1. Create instance (azkaban server)
Currently, You can use our existing instance-azkaban-server ( IP:35.198.210.190 )
> we don't have azkaban-server image right now (will update soon)

2. ssh to azkaban server and type the following command.   
```shell
cd /opt/azkaban-web-server-0.1.0-SNAPSHOT/
sudo bin/azkaban-web-start.sh # start azkaban server 

# To stop
sudo bin/azkaban-web-stop.sh 
```
![start azkaban](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/1.%20azkaban%20server%20-start.JPG)   

3. open `" http://External IP:8443 "`
> http://35.198.210.190:8443    
> username: kunaphas_kon   
> password: kun@ph@$1   

![login ](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/3.%20azkaban%20home.JPG)   


### **Azkaban Executor**

1. Create instance 
> any instance
> [1 Variantcaller ](https://github.com/si-medbif/idap-azkaban-jobs/wiki/3-Annotation--instance)  
> [2 Annotation ](https://github.com/si-medbif/idap-azkaban-jobs/wiki/3-Annotation--instance)  
> [3 Analytic Tools](https://github.com/si-medbif/idap-azkaban-jobs/wiki/3-Annotation--instance)   

2.  ssh to azkaban executor instance and type the following command.
```shell
cd /opt/azkaban-exec-server-3.30.1/
sudo bin/azkaban-executor-start.sh

# To stop
sudo bin/azkaban-executor-stop.sh 
```
![start azkaban exe](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/2.%20azkaban%20exe%20-start.JPG)

