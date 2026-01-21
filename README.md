# Auto Scaling Group (ASG) and Load balancer
## Introduction
## Auto Scaling Group (ASG) :
## An Auto Scaling Group automatically manages a fleet of EC2 instances based on demand. It ensures that your application always has the right amount of compute capacity by:
- Scaling out (adding instances) during high traffic
- Scaling in (removing instances) during low traffic
- Replacing unhealthy instances to maintain reliability
ASGs are defined with parameters like minimum, maximum, and desired capacity, and they respond to metrics such as CPU utilization or custom CloudWatch alarms.
## Loadbalancer :
## A Load Balancer distributes incoming traffic across multiple targets (EC2 instances, containers, or IPs) to prevent any single resource from being overwhelmed. AWS offers several types:
- Application Load Balancer (ALB) – Best for HTTP/HTTPS traffic with advanced routing
- Network Load Balancer (NLB) – Optimized for high-performance TCP traffic
- Gateway Load Balancer (GLB) – Ideal for third-party virtual appliances

## Steps :

## 1. Launch Template

## Launch 3 templates i.e Home-LT,Laptop-LT,Mobile-LT

### - Name the template
### - use your own AMI or by quick start you can make a template by writing a user data script
### - Launch the template
![](pic1.png)
![](pic2.png)
![](pic3.png)
![](pic4.png)

## 2. Create Auto Scaling Group (ASG)

### 1. Home-ASG
### - Name the autoscaling group and select the template
![](pic5.png)

### - Select atleast two availibility zones
![](pic6.png)

### - give the instances capacity
### Desired,Min,Max
### As the Home-ASG is static ASG so you don't need to change the number so
### 1. Desired= 2
### 2. min= 2
### 3.max= 2
![](pic7.png)

### As this is static ASG then you have to choose no scaling policy
![](pic8.png)

### 2. Laptop-ASG
### To create Laptop-ASG follow the ateps which we use to create Hme-ASG 
### But you have to make one change as this is Dynamic ASG then we have to set different instance capacity i.e 
### 1. Desired= 3
### 2. Min= 2
### 3. Max= 7
![](pic9.png)

### AS this is Dynamic ASG then we have to select "Target tracking scaling policy"
- Scaling policy name 
- Metric type
- Target value

### 3. Mobile-ASG
### To create Mobile-ASG follow all the steps which we use to create Mobile-ASG as this ASG also Dynamic but it is schedule

### Schedule autoscaling group :
You create a scheduled action that tells the ASG to adjust the number of EC2 instances at a specific time. This is useful when you know in advance when traffic will increase or decrease.

### Create a Schedule action :
- Name the schedule action- big billion sale 
- give the capacity for instances
 1. Desired= 8
 2. Min= 2
 3. Max= 15
 - select the recurrence
 - by selecting the cron you can customize your own date,time when you want to increse or decrease the instances
 - the order cron is minute,hour,date,month,day of week
 - Then give th end date and time 
 ![](pic22.png)

 ![](pic11.png)
## 3.Create Target Groups 

### 1. Home-TG
- Name the target group
![](pic12.png)
- give the health check path= /
![](pic13.png)
- create the target group

### 2. Laptop-TG
 - follow the previous steps 
 - but you have to give helathcheck path as= /laptop/
 ![](pic17.png)

### 3. Mobile-TG
 - healthcheck path as= /mobile/
 - use previous steps to create target group

 ## 4. Attach target groups to autoscaling groups 

 ### select the autoscaling group and attach the respective target group to it
 ### 1. Mobile-ASG
 ![](pic23.png)
 ### Do the step for Home-ASG and Laptop-ASG
 ## 5. Create a Loadbalancer
 ### Create an application loadbalncer
 ![](pic24.png)
### 1. Name the Loadbalancer
![](pic25.png)
### 2. Select the Availibility Zones
![](pic26.png)

### 3. Select the Security Group
![](pic27.png)

### 4. Select the target group on which by default you want to visit

### 5. Now add the Listners rules 

![](pic28.png)
1. Mobile-rule
- Name the rule 
- give the path condition
![](pic29.png)
- Add the target group
- add rule

2. Laptop-rule
- Name the rule
- give the path condition 
![](pic30.png)
- add the targest group
![](pic31.png)
- add rule

### Now there will be 3 rules
![](pic32.png)
### now copy the Dns of application load balancer and hit on browser
![](pic33.png)
![](pic34.png)
![](pic35.png)
![](pic36.png)
![](pic37.png)
![](pic38.png)





