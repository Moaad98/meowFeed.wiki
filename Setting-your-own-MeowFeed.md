Welcome to the meowFeed wiki!
instructions on Setting your own MeowFeed : 
first the smart cat feeder:
1. using Arduino ide flash this file first to your esp32 board to calibrate the load cell [Calibration.ino](https://github.com/Moaad98/meowFeed/blob/main/load%20cell%20setup/Calibration.ino) see the instructions that will be shown in the serial monitor and save the calibration value . 
2. using Arduino ide flash the image file [sketch_oct1b.ino](https://github.com/Moaad98/meowFeed/blob/main/Servo%20plus%20load%20cell/sketch_oct1b.ino)
into your esp32 board but first, change the wifi credentials,and change the calibration value to the value from step 1 .
3. flash this file [esp32_camera_mjpeg.ino] (https://github.com/Moaad98/meowFeed/blob/main/esp32_camera_mjpeg/esp32_camera_mjpeg.ino) using arduino ide to the esp32-cam board after changing your wifi credentials in the [home_wifi_multi.h](https://github.com/Moaad98/meowFeed/blob/main/esp32_camera_mjpeg/home_wifi_multi.h) then save the local ip of the camera generated and shown in the serial monitor to use it in step 4 .
4. using ngrok [ngrok.exe](https://github.com/Moaad98/meowFeed/blob/main/ngrok-v3-stable-windows-amd64/ngrok.exe) after setting ngrok use this command in the terminal : ngrok http *your local camera ip url from step 3* , and a new link will be generated copy it for future use - note this link is only valid for 8 hours using ngrok free plan .
5. using Android Studio open the app [meow feed app](https://github.com/Moaad98/meowFeed/tree/main/meow%20feed%20app) and change only the link in this line videoView.setUrl(" https://9e9a-176-106-227-249.ngrok-free.app/mjpeg/1"); in  meow feed app/app/src/main/java/com/example/myapplication/LiveFootage.java to the link generated in step 4. note please add /mjpeg/1 to the end of it .
6. install the app to your device after turning usb debugging option on your android phone and now everything should work .
7. enjoy the MeowFeed smart feeder and app .
  
