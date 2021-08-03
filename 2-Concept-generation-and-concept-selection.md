# 2.1  Establishing functions

  Table 1: list of all identified functions

|Sl.No|Functions|
|-----|---------|
|1|Should draw multiple patterns|
|2|Hold the pen|
|3|Hold the paper|
|4|Should draw pattern on stickey paper|
|5|Move in x and y direction|
|6|Indicate when drawing is completed|
|7|Should be able to draw 2-3patterns/per min|
|8|Indicate when ink is over|
|9|Draw pattern using proffered color|


## 2.2 Function tree
![function tree](https://user-images.githubusercontent.com/83648937/122967750-6bb62e00-d3a8-11eb-957c-4c0c54dc8f60.png)


## 2.3Function clustering
![function clustering png](https://user-images.githubusercontent.com/83648937/122969588-71ad0e80-d3aa-11eb-8026-1504f34210eb.png)

## 2.4 sub-system identified
 1.Interferance unit

2.Paper handling unit

3.Pen handling unit

## 2.5 Establishing means-Morphological Chart

|Sl.no|Sub-functions|Means-1|Means-2|Means-3|Means-4|
|-----|-------------|-------|-------|-------|-------|
|1|Sense the paper|![download](https://user-images.githubusercontent.com/83648937/121080944-ae4d0780-c7f9-11eb-8f51-374a80710478.jpg) infrared sensor|![download (1)](https://user-images.githubusercontent.com/83648937/121081268-1f8cba80-c7fa-11eb-8bbd-e86b7c5efa0f.jpg) proximity sensor|![download (2)](https://user-images.githubusercontent.com/83648937/121081568-83af7e80-c7fa-11eb-8b3b-6744da983587.jpg) optical sensor||
|2|Drawing pattern|![download (7)](https://user-images.githubusercontent.com/83648937/121083342-eefa5000-c7fc-11eb-9892-193f9cd3c43f.jpg) SG servo motor|![download (8)](https://user-images.githubusercontent.com/83648937/121083543-31bc2800-c7fd-11eb-8a53-51c11828e97f.jpg)   Stepper motor|![download (9)](https://user-images.githubusercontent.com/83648937/121083635-4f898d00-c7fd-11eb-8b97-e4246978d331.jpg) DC motor|![download (11)](https://user-images.githubusercontent.com/83648937/121156124-0de0fc80-c866-11eb-9449-d0d2472e7950.jpg) BLDC motor|
|3|Indicators|![download (3)](https://user-images.githubusercontent.com/83648937/121082159-53b4ab00-c7fb-11eb-95f6-1ad6982173c6.jpg) LED|![download (4)](https://user-images.githubusercontent.com/83648937/121082253-75159700-c7fb-11eb-906e-a4cd81aa0fb9.jpg)buzzer|![images (1)](https://user-images.githubusercontent.com/83648937/121082424-b443e800-c7fb-11eb-90d0-ed0440563837.jpg)speaker |![download (5)](https://user-images.githubusercontent.com/83648937/121082747-2c121280-c7fc-11eb-9ad0-f60783dcfa68.jpg) LCD screen display|
|4|Holding pen|![download (6)](https://user-images.githubusercontent.com/83648937/121082906-6085ce80-c7fc-11eb-8f1a-0c32de45abd8.jpg) Servo motor|![F35IBLWIVO4K3CR](https://user-images.githubusercontent.com/83648937/121083163-b490b300-c7fc-11eb-8aef-d9b0dd34b6c2.jpg) Pen collar|![download (10)](https://user-images.githubusercontent.com/83648937/121155895-d70ae680-c865-11eb-82c3-28a5d113636a.jpg) robotic clamp||

# 2.6 Concept generation
## 2.6.1 concept 1
![IMG_20210603_134517](https://user-images.githubusercontent.com/83648937/121141473-9bb5eb00-c858-11eb-99f5-f586ca775630.jpg)

                        
                                                           fig 1. conceptual design 1
## 2.6.2 Concept 2
 ![WhatsApp Image 2021-06-08 at 1 26 51 PM (1)](https://user-images.githubusercontent.com/83648937/121147732-c5721080-c85e-11eb-889b-8fcf5747e999.jpeg)
   
                                                           fig 2. conceptual design 2
## 2.6.3 concept 3
![32cf782e-d414-455e-9429-a837434b80b9](https://user-images.githubusercontent.com/83648937/121148991-e38c4080-c85f-11eb-85f8-ff48f86e027e.jpg)
                                                          
                                                           fig 3. conceptual design 3
## 2.6.4 concept 4
![3251a4d4-1ff7-49df-9fb4-6663cf3c5413](https://user-images.githubusercontent.com/83648937/122896717-fa09c000-d366-11eb-9205-f6f8db0dba8e.jpg)
                                                       
                                                             fig 4. conceptual design 4



 # concept selection
## 4.1 Weightage
|Sl.no|Objectives|Weightage|
|-----|----------|---------|
|1.|Drawing specific shape|9|
|2.|Semi-automatic|8|
|3.|Should draw on stickey paper|7|
|4.|Cost of Bot|6|
|5.|Easy to handle|5| 

## 4.2 Pugh chart
|Desgine Objective|Weight|Concept.1|Concept.2|Concept.3|Concept.4|
|-----|------|---|---|---|---|
|Drawing specific shape|9|++|++|Datum|-|
|Semi-automatic|8|-|-|Datum|+|
|Should draw on stickey paper|7|++|+|Datum|+|
|Cost of Bot|6|+|-|Datum|-|
|Easy to handle |5|+|-|Datum|-|
|+score||27|25||15|
|-score||8|19||20|
|Total||+35|+6||-5|

## 4.3 Justification of Scores Given
|Sl no|Concepts|Objective|Scores|Justification|
|-----|--------|---------|------|-------------|
|1.|Concept 1|Drawing specific shape|+18|able to draw circles, curves, straight lines etc|
|||Semi-automatic|-8|some push should be used|
|||Should draw on stickey paper|+14|perfectly draws on stickey papers|
|||Cost of Bot|+6|cost is less then datum|
|||Easy to handle|+5|size is small so easy to handle|
|2.|Concept 1|Drawing specific shape|+18|easily draws different shapes (curves and lines)|
|||Semi-automatic|-8|its not a semi-automatic bot needs some operation|
|||Should draw on stickey paper|+7|it is perfectly draws on paper|
|||Cost of Bot|-6|cost of robotic arm is little high|
|||Easy to handle|-5|not easy to handel because of robotic arm|
|3.|Concept 1|Drawing specific shape|Datum|N.A|
|||Semi-automatic|Datum|N.A|
|||Should draw on stickey paper|Datum|N.A|
|||Cost of Bot|Datum|N.A|
|||Easy to handle|Datum|N.A|
|4.|Concept 1|Drawing specific shape|-9|it can only draw lines and not circles or curves|
|||Semi-automatic|+8|its semi-automatic|
|||Should draw on stickey paper|+7|yes its able to draw on stickey paper|
|||Cost of Bot|-6|cost of bot is little high|
|||Easy to handle|-5|bot is big and not able to handel easily|

## 4.4 Selected Concept
![IMG_20210603_134517](https://user-images.githubusercontent.com/83648937/121141473-9bb5eb00-c858-11eb-99f5-f586ca775630.jpg)

## 4.5 Details of Concept 1
|Sl no|Sub functions|Means|
|-----|-------------|-----|
|1.|sensing the paper| proximity sensor|
|2.|holding the pen|pen collar|
|3.|motion of pen|SG90 servo motor|
|4.|drawing pattern| stepper motor|
|5.|Commands for user|through code|

