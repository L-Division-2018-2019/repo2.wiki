# Problem Definition
###  Design a machine which should clean the waste which is present only on the sand and the machine should not get stuck in the sand and should be cost efficient.The cost of the machine should not exceed Rs.5000 and should be able to clean upto 5 mtrs and should work for a time up to  3 hours.Machine should be able to pick up the waste and should be able to drop the sand if any picked and should pass the picked up waste to a container for disposal later.  

***


                         Table.1 List the inputs,outputs of the system
Inputs|Outputs
-|-
Energy|Mechanical Work 
Directions by user|Mechanical work    
-|Garbage(Material)

## BLACK BOX
![](https://user-images.githubusercontent.com/46966415/52735695-2f12e480-2fee-11e9-9ed9-8e82cc5e7674.png)


***


## List of the functions
1.Picks the waste.


2.Drops the sand if picked.


3.Passes the waste to the container.

4.Movement of bot.


***



## User interaction-System behaviour table

|User interaction|System Behaviour|
|----------------|----------------|
|1)MOVEMENT||
|Input through Remote|Movement of parts as directed by the user|
|2)Pick up Waste||
|Input through Remote|Movement of robotic arm to collect the waste|
|3)Dropping of Sand||
||Allowing the sand to drop back through the holes|
|4)Placing||
|Input through Remote|Storing the waste in the trash box|




***



       
## FUNCTIONAL TREE
![](https://user-images.githubusercontent.com/46966415/52738472-bc593780-2ff4-11e9-966d-04bfb02208f3.png) 








***


## GLASS BOX
![](https://user-images.githubusercontent.com/46966415/52741400-3ee4f580-2ffb-11e9-89dc-107c9ebe702d.png)



                     




***




## Morphological Chart
FUNCTIONS|MEAN 1|MEAN 2|MEAN 3|MEAN 4
-|-|-|-|-
1.Picking of waste|![](http://www.hungary1956-movie.com/Dog/Cat-Pets-Pooper-Pickup-Scooper-Puppy-Waste-Picker-Tidy-For-Small-Medium-Large-XL-Pets-Best-Long-Handle-Portable-Jaw-Claw-Rake-Heavy-Duty-Metal-Springs-Indoor/Outdoor-Use---Grass-Snow-Dirt-F0WO07CHF1R34656-4565_9.jpg)|![](https://www.oreilly.com/library/view/mastering-ros-for/9781788478953/assets/45eac52e-40da-4b8e-a35b-3e6a59f07139.jpg)|![](https://i.ytimg.com/vi/860LJxp8wfk/maxresdefault.jpg)|-|-
2.Drops the sand|mesh ![](https://i.ebayimg.com/images/g/0vIAAOSwj85YRpYh/s-l640.jpg)| blower motor ![](https://images-na.ssl-images-amazon.com/images/I/71IUgZ7zhLL._SX466_.jpg)|blower fan ![](https://cdn.shopify.com/s/files/1/0276/2543/products/Blower_Fan_1024x1024.jpg?v=1539978626)|-
3.passing the waste|conveyor belt ![](https://cpimg.tistatic.com/03684749/b/5/Conveyor-Belts.jpg)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTitqVoij3pSWp1fo98Ww743px--iM-oy74HqzpMp4eBkLqWoGLFw)|-|-
4.store waste in container|plastic bag ![](https://c.shld.net/rpx/i/s/pi/mp/10139695/prod_18650250607?src=http%3A%2F%2Fd1k0ppjronk6up.cloudfront.net%2Fproducts%2F1000001825%2FMaster_Images_Master_Variants_Variant_1500_281432.jpg&d=03d928a4c58d75ba732f4669566a4f7e9ee651eb&hei=245&wid=245&op_sharpen=1&qlt=85)| metal Trash can ![](https://www.kmart.co.nz/wcsstore/Kmart/images/ncatalog/f/4/38256844-1-f.jpg)|fiber can ![](https://images.uline.com/is/image//content/dam/images/S/S14000/S-13527W.jpg?$MediumRHD$&iccEmbed=1&icc=AdobeRGB)|-
5.movement of machine|wheels ![](http://www.tinyosshop.com/image/cache/data/Robotics/wheels/G51764B0F501BE-1-800x800.jpg)|conveyor wheels ![](https://image.ec21.com/image/chinaundercarriage/oimg_GC08465977_CA08466145/6-Ton-Rubber-Crawler-Undercarriage-Rubber-Track-Chassis-.jpg) |-|-




***


## DESIGN IDEA 1
![](https://user-images.githubusercontent.com/46966415/52741785-3214d180-2ffc-11e9-9dd2-ae35fbfa4685.png)

***

## DESIGN IDEA 2
![img-20190214-wa0007](https://user-images.githubusercontent.com/46890629/52746635-fa138b80-3007-11e9-8be5-ba51c4e82dc1.jpg)

***
## DESIGN IDEA 3
![img-20190214-wa0006](https://user-images.githubusercontent.com/46890629/52747250-575c0c80-3009-11e9-97a7-a77537fee73e.jpg)

***
## DESIGN IDEA 4
![img-20190213-wa0013](https://user-images.githubusercontent.com/46890629/52747413-b9b50d00-3009-11e9-84eb-6198cc301f88.jpg)

***



## PUGH Chart
|Objectives|Weightage|
|----------|---------|
|Safety|9|
|Ease of use|8|
|Cost|7|
|Use of standard parts|6|


|Objectives|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----------|-------------|-------------|-------------|-------------|
|Safety|0|Datum|-|0|
|Ease of use|-|Datum|-|0|
|Cost|-|Datum|0|0|
|Use of standard parts|-|Datum|-|-|
|Score(+)|0|0|0|0|
|Score(-)|21|0|23|6|
Total|-21|0|-23|-6|

The Best Concept Selected is Design Idea 2.
***


***
