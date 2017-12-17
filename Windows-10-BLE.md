In this section we will be experimenting with how to communicate with your BLE device with a Windows computer that has built-in Bluetooth 4.0. I've personally tested this with an Asus UX303LN laptop that has Bluetooth 4.0. If you have a PC without built-in Bluetooth you can get a cheap BT 4.0 dongle on Amazon for around $5.

## Turn on Bluetooth
This is pretty obvious, but don't forget to do it! To turn on Bluetooth in Windows go to the task bar at the bottom right, click the little "expand" arrow and double click the Bluetooth icon.

[[]]

Alternatively you can go to the Start menu and search "Bluetooth" and click on the first result that pops up.

[[]]

This should now bring you to the Bluetooth settings window:

[[]]

Turn on Bluetooth by clicking the little slide switch so that it's blue:

[[]]

## Pair with Reflowduino
Now that you have Bluetooth turned on, click "Add Bluetooth or other device" at the top. This should bring up a window which shows available Bluetooth devices nearby, including your Reflowduino.

[[]]

Click on "Reflowduino" and it will prompt you to enter a passcode to pair with it. Enter "123456" (without quotes) and click "Connect":

[[]]

You should now see the Reflowduino appear in the list of "Other devices":

[[]]

## Installing BLE Application
Unfortunately by default we can't just create a Bluetooth COM port and talk with the module directly as we could do with traditional Bluetooth 2.0. Instead, we need to get a program that scans and connects to nearby BLE devices. A nice free one I found that works is [Bluetooth LE Lab](https://www.microsoft.com/en-us/store/p/bluetooth-le-lab/9n6jd37gwzc8) which has a clean interface and works great! Open the link in Microsoft Store, download and install it, and open it. You should be greeted by a screen that shows the Reflowduino.

[[]]

Select the Reflowduino and you will see a list of services and characteristics. Look for the characteristic "0000FFE1-0000-1000-8000-00805F9B34FB". Note that you can deselect the "services" box to make it easier to locate this characteristic.

[[]]



