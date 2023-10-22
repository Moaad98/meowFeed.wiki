Summary for Project's Supervisor

problem : as a computer science student I spend most of my day at the campus and sometimes I do not have the time to go back to my apartment to feed my cat mid day .
solution : smart cat feeder that using it you can feed your cat remotely.  

stage 1 : after watching many youtube videos that use arduino boards and servo motors we began our design process we saw that in order to make our feeder we need arduino board and servo motor so we began looking up the hardware and the different types of it we picked esp32 board, we ordered the hardware online .
when the hardware arrived we began to explore the way it does work with exploring the arduino ide to with it you can install sketches on the esp32 board and watched many tutorials on how to connect the servo to the esp32 board and how it controls it .
and from there we began our search for a way to make controlling the servo work remotly and here we were introduced to blynk .


time : 5 hours.

![image](https://github.com/Moaad98/meowFeed/assets/18658594/fdd06bc3-29f4-4129-a48b-1cd091360d29)



construction of the feeder v1: 

after designing and understanding how the servo motor works (we had 180 degrees servo at this time) we saw that we could construct the food dispenser using 1 pringles can and one pickles can - the pringles can would act as the food saver and the pickles can acts as a base and in it we attached the servo motor and the horn of it we attached to the pringles can , in that way when the servo move the whole pringles can move with it , both cans have holes in them to dispense the food to the plate.

we had a hard time making holes in them because we did not have the right tools , we only had 1 small knife ,a lighter and zip ties so we tried many times we used a lot of pringles cans and pickles cans in order to complete our design .

then we had a major problem: after testing the feeder with real cat food some food was getting stuck between the base (pickles can) and the food saver(pringles) and that will make the feeder stop working correctly unless we removed the stuck food and even some food was slipping down to the ground . 


time : almost a week - each day at least 5 hours .

![WhatsApp Image 2023-10-22 at 20 14 40](https://github.com/Moaad98/meowFeed/assets/18658594/754c554d-57e8-4a24-973d-df1c66255a05)
![WhatsApp Image 2023-10-22 at 20 15 15](https://github.com/Moaad98/meowFeed/assets/18658594/0f01aee8-b65b-44c6-b1a9-d762c4168125)




building the app v1: 
after being introduced to blynk , we began our process of connecting the esp32 board to blynk account , we watched many tutorials to understand how blynk works 
when you connect your ESP32 board to Blynk, you create a bridge between your hardware and the Blynk cloud server, allowing you to remotely control and monitor your IoT devices via a user-friendly mobile app or web interface.
after testing the servo motor movement remotely, we understand that blynk offers an API that allows developers to integrate Blynk services into their own applications, websites, or services and here we began building our android app that have blynk integration it has only one button just to move the servo.


time : 2 days - each day 5 hours at least.


![image](https://github.com/Moaad98/meowFeed/assets/18658594/34c82bf5-c25b-4a97-a6d3-843f2f7e2754)








construction of the feeder v2: 

after facing many problems in the construction of the feeder v1 and the final product was not good enough and was so simple  we contacted , Roi - our project's supervisor and we decided to add portion control feature and camera integration and Roi suggested to us to 3d print the feeder for better design and that is what we did , at first we spent many hours trying to design the feeder in 3d design softwares we used shapr3d app (ipad) and onshape online software , we spent hours trying to learn how to use these softwares and we succeeded to design part of the project but we are not experienced with this, so we asked some friend about this and he told us for us it is best to find some premade stl files online unless we want to print multiple times, and after intense search we found something we can print.
We found it on a site called ThingiVerse.  
![image](https://github.com/Moaad98/meowFeed/assets/18658594/1fc2a1a7-0278-4491-aff3-2eac5c76e20e)
![image](https://github.com/Moaad98/meowFeed/assets/18658594/1fc55792-ee54-468d-914a-2d24e413c8cc)

![image](https://github.com/Moaad98/meowFeed/assets/18658594/1e4a3f70-dce6-4671-bb27-658cd5716a5c)


for the portion control feature and camera integration we ordered additional hardware .

after getting the 3d print and the new hardware we began assembling the 3d printed parts , while trying to place the servo in the intended place one of the plastics that hold the servo cracked we taped it and we started testing the food dispenser it was working properly so we moved to the food scale plate , to build the food scale we had attach the load cell to the plate but setting up the load cell took two days. We had challenges sourcing screws of the right dimensions but managed to find them eventually.
and after building it we found out that we need to solder the iron pins of the load cell onto the load cell board hx711 to read values from the load cell luckily Moad's friend works in phone repairing lab and he managed to solder it like we needed.

we started to test everything we built everything was working fine but suddenly the cracked plastic thingy from before broke and the servo was loose so we reattached and glued the servo and the plastic thingy using silicon glue.
within testing, we wrote the hardware codes for the load cell hardware (HX711) and the Arduino, for the scale to set it up at first we used a test code to get the load cell calibration value, that value we used into the Arduino code.
as for the Arduino code we linked the load cell to Blynk cloud , in that code we fetched the weight.  


time: 5 days each day at least 8 hours.




![image](https://github.com/Moaad98/meowFeed/assets/18658594/23d4b107-14ed-4755-a1ab-89b512a8c1f8)
![image](https://github.com/Moaad98/meowFeed/assets/18658594/cbc74034-66a1-4c00-bd1a-e371b812ed5a)
![image](https://github.com/Moaad98/meowFeed/assets/18658594/266b0951-6b13-455a-93e2-b518eb1eb61c)



building the app v2: 
First we brainstormed and sketched the app design on paper (digital paper - Ipad) including the classes, tables and functions - diagrams we needed, we started to build the Android app using Android Studio and because we took 200 hours Android app development course in the summer, working on the app was smooth . 

the Setup: 
first time entering the app you have to input your name and your cat's name and adding the cat's image from your gallery these values later used in the main screen .
problem we faced during implementing adding image feature was that the image was saved in the cache so every time we exited the app the image path was not valid so we implemented the adding image feature to get the image from the external storage and save it to the internal storage of the app.
![image](https://github.com/Moaad98/meowFeed/assets/18658594/72013202-0dfa-4950-8654-21fcefb0af91)


Main Screen:
in the main screen when you open it a welcoming phrase appears [ good night / good evening / good morning / good afternoon ] based on the time and then [your name] and in the main screen you have to option to feed your cat now or schedule feeding by picking time and date (we used fragments to implement it) and your cat image shows up.
 
when feeding your cat the user can see random gif of a cat waiting before feeding it and after pressing a  random gif of a cat preparing food appears and after dispensing the food a random gif of cat eating appears .

on the bottom appears a scale - a live scale , that through it you can see the exact weight of the food dispensed to the plate in real time (every 10 sec it refreshes)
3 buttons to take you to different activities:
cat cam , food intake, feeding guidelines.
![image](https://github.com/Moaad98/meowFeed/assets/18658594/2fd2c8fe-b3a6-4209-9e8d-6c52005a6b2b)
![image](https://github.com/Moaad98/meowFeed/assets/18658594/c79ed420-733b-41ea-a25c-124bff713ce7)
![image](https://github.com/Moaad98/meowFeed/assets/18658594/97793c0c-1b15-43c3-b56f-4511ba1ee79d)
![image](https://github.com/Moaad98/meowFeed/assets/18658594/f93832e4-8ae2-44ad-83e0-1ebeb844e2ad)
![image](https://github.com/Moaad98/meowFeed/assets/18658594/892acb4c-68f8-4960-a0ca-8d9096df2787)
![image](https://github.com/Moaad98/meowFeed/assets/18658594/577fdc59-4bac-46a9-acbe-c86a92eb44d2)
![image](https://github.com/Moaad98/meowFeed/assets/18658594/cba58c9b-a5db-4ebe-9e9b-1bf1a3705274)




food intake: 
here appears a chart that in it you can see how much your cat eats per day in a certain month you pick and the average and total amount .
we implemented it using data base that stores every time we feed the cat the weight of the food on the plate after dispensing and how much dispensed and  
we calculated the eaten value based on the previous values of last feeding operation data. 
here is the equation : toupdate.getTotalWeight()-(meow.getTotalWeight()-meow.getDispensed())  - meow is the previous feeding details.

![image](https://github.com/Moaad98/meowFeed/assets/18658594/407a02a9-3b83-4ca0-9cce-be45ef6c0201)




feeding guidelines screen:
here you can see feeding guidelines for your cat and you can learn more by pressing learn more and it will take you to a cat diet expert video on youtube.

![image](https://github.com/Moaad98/meowFeed/assets/18658594/c6b5162e-faac-4a31-bff6-3a8c772188c1)



cat cam:
here you can see live stream of your cat through the camera that is attached to the dispenser .

implementing cat cam (most challenging part of our project- easy solution) : 
so after testing the esp32-cam module and learning how it works - it generates a local ip address through it you can see the live footage of the camera but only locally (if you connected to the same Wi-Fi) we began our search for a way making this not local but public for anyone to see.

firebase : 
first way of doing this was using firebase real time data base we did not know anything about firebase so we spent hours trying to figure how does it work and how to integrate in Arduino ide to use with the esp32-cam we watched tutorials , we tried to send frames from the esp32 cam to the real time data base but something was not working properly - we spent two days debugging and we did not find the problem we succeeded to send data to the real time db but the esp32 cam was telling us it failed to send it and then we did not know how to fetch the frames from the database so we moved to another way because the lack of time.

ngrok: is a cross-platform tunneling tool that allows you to expose a local server or web application to the wider internet , you just give the local link you have in our case the local ip address of the camera and it does provide you with a link that is accessible to the public . we tried doing this but it did not work for us we did not know why in that time.
the link was not loading when opening it , we searched for a solution and spent many time trying to fix this we tried port forwarding we tried different service that do the same called local tunnels and we did not succeed .

we were very hopeless at that time we even tried doing youtube live stream in OBS and we tried also a way of generating rtsp link from the esp32 cam .

but then we found out that when we open the local ip address of the camera to view the live stream two times the second time it does not appear and then it hit me we were trying to view the ngrok generated link when we have the camera local link running on separate tab so we closed and BAAAAAAAAAM it works . 


time : 13 days - each day at least 10 hours .

![image](https://github.com/Moaad98/meowFeed/assets/18658594/ecbcb000-3b80-4d30-9f5c-6d6f143c3daf)
![image](https://github.com/Moaad98/meowFeed/assets/18658594/d4f30344-b258-4d6b-82cb-67c11503e130)



promo video - time spent 1 day :  5-6 hours bonus time 


