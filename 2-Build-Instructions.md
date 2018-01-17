## A. Create Instance 
1. Login to google cloud console =>[Click Me](https://console.cloud.google.com/compute/instancesAdd?project=pilotwgs)   
Project=pilotwgs

* Select VM instance menu and click "create instance"    
![create instance ](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/1.%20GC%20create%20instance.JPG)  

* Config all fields     
![create instance ](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/2.%20GC%20config%20instance.JPG)   
* Boot Disk    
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

* Finally
Wait until new instance ready and you are good to go
![ finish ](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/4.%20GC%20finish.JPG)   


### Label Convention
![ Label   ](https://github.com/si-medbif/idap-azkaban-jobs/blob/master/Docs/3.%20GC%20config%20instance%20add-label.JPG)   
**These are the key: value pair for GCE label.   **  
We can add this during the instance creation from the console.  
*   creator: (So we know who create the instance)  
*   status: {testing, alpha, beta, production} -- the status of the server.   
*   region:  {asia-northeast1, asia-southeast1, asia-east1, ...}   
*   component: {database, analytic-tools , ....} 
*   state: {rama, siriraj, icbs} โครงการ หรือ โปรเจ็คย่อย
*   heath: {red, green, yellow} red = ERROR, Cannot launch |  yellow = Need Help (Tools)  | green = all fine

**Label keys and values must conform to the following restrictions:   **
* Keys and values cannot be longer than 63 characters each.   
* Keys and values can only contain lowercase letters, numeric characters, underscores, and dashes. International  
  characters are allowed.   
* Label keys must start with a lowercase letter and international characters are allowed.   
* Label keys cannot be empty.   

Reference: https://cloud.google.com/compute/docs/labeling-resources 

***

## B. Setup Azkaban cluster 