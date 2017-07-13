The Bluetooth Shield integrates a Serial Bluetooth module. It can be easily used with Arduino /Crowduino for transparent wireless serial communication. You can choose two pins from Arduino D0 to D7 as Software Serial Ports to communicate with Bluetooth Shield (D0 and D1 is Hardware Serial Port). It also expand five analog IOs that you can use it to connect other devices.

![1](https://www.elecrow.com/wiki/images/thumb/4/4d/Bluetooth_Shield.jpg/400px-Bluetooth_Shield.jpg)

Features:

Crowduino/Arduino compatible. •Standard Shield designed that you can use it easily. •Up to10m communication distance in house without obstacle •UART interface (TTL) with programmable baud rate (SPP firmware installed) •Default baud rate: 38400, data bits: 8, stop bit: 1, Parity: No parity •Default PINCODE:”0000” •A full set of configuration commands •On board PCB antenna •FCC ID certificated.

Application Idea

1. Communicate with two Bluetooth Shield. 
2. Use your Android phone to control the Arduino car.
3. Communicate with your computer.

Specification

Voltage:  min:2.8v   ;max:3.5v.

Current:  min:3mA     ;max:100mA;

Communication Distance(in house):    max:10m;

Protocol:Bluetooth V2.0 with SPP fireware;

Interface: Uart Serial Port(TTL);

Supported Baudrate: 9600,19200,38400,57600,115200,230400,460800 bps;

ESD contact discharge:±4KV;

ESD air discharge:±4;

Interface


![3](https://www.elecrow.com/wiki/images/thumb/9/93/Interface_of_bluetooth_Shield.png/600px-Interface_of_bluetooth_Shield.png)


Usage

Communicating between two Bluetooth Shield

![4](https://www.elecrow.com/wiki/images/thumb/f/f1/Upload1.jpg/600px-Upload1.jpg)

The demo will show you how to communicate between two Arduino/Crowduino through Bluetooth Shield.For the special applications,you may need to write the code by yourself.

Download the [http://www.elecrow.com/wiki/images/c/c9/Bluetooth_Demo_Code.zip](1) for the shield,and unzip it into the path of Arduino Libraries.This library includes two sketch,one for Master and the other for Slave.Make sure [http://www.elecrow.com/wiki/images/d/d3/SoftwareSerial.zip](2) is included as well.

![4](https://www.elecrow.com/wiki/images/thumb/a/ab/Upload2.jpg/450px-Upload2.jpg)

Upload the sketch Master.ino and Slave.ino to two separate Arduino/Crowduino.

Open two [http://www.elecrow.com/wiki/images/b/b2/Sscom32E.zip](3) on your PC,with the setting of 38400,8,1,N.Open the two Com Port of Arduino/Crowduino.

Plug the Bluetooth Shields to the Master board and the Slave Board, and reset the two boards.
Then you will see the red and green LED on the board are flashing in interval indicting they are inquiring for each other. After a while only the green led is flashing one time per second indicating that they are connected. There's also some information printed on the two terminal as following.

![5](https://www.elecrow.com/wiki/images/7/7d/Upload3.png)  

The connection is successful now,and you can type any character on the Serial Terminal and send to each.

Connecting Bluetooth Shield to Android Phone

![6](https://www.elecrow.com/wiki/images/8/85/BtAndroid.jpg)

This demo will show you how to connect Bluetooth Shield to Android Phone. Here we test on HTC Legend with Android 2.2.For the special applications, you may need to write the code by yourself.

Download the [http://www.elecrow.com/wiki/images/c/c9/Bluetooth_Demo_Code.zip](5) for the shield,and unzip it into  the path of Arduino Libraries. This library includes two sketch, one for Master and the other for Salve. Make sure [http://www.elecrow.com/wiki/images/d/d3/SoftwareSerial.zip](7) is included as well.

Plug the Bluetooth  Shield onto the Arduino/Crowduino, and upload the Slave.ino to the board.Open the Serial Terminal with setting of 9600, 8, 1, N.

![7](https://www.elecrow.com/wiki/images/5/5c/Sscom.png)

Download an Serial Terminal for Android to the phone.[https://play.google.com/store/apps/details?id=mobi.dzs.android.BluetoothSPP&feature=search_result#?t=W251bGwsMSwxLDEsIm1vYmkuZHpzLmFuZHJvaWQuQmx1ZXRvb3RoU1BQIl0.](8)
we find an apk(Bluetooth SPP) in Chinese.Install the apk.

Enable the bluetooth function and scan for devices. You will find the CrowBTSlave device.

Select and pair with the "CrowBTSlave", input the PIN code 0000, choose OK.

![9](https://www.elecrow.com/wiki/images/thumb/0/07/PutPIN.jpg/300px-PutPIN.jpg)

Now let's open the Bluetooth SPP on Android. It illustrates Press [search] key to find Bluetooth-enabled device.and there will be a list of devices found shown the phone.

![10](https://www.elecrow.com/wiki/images/thumb/b/be/OpenADK%26search.jpg/300px-OpenADK%26search.jpg)

Select "CrowBTSlave", and press connect key, wait a second, the connection will be established. And you can receive and send any character through this terminal.

![11](https://www.elecrow.com/wiki/images/9/9a/Send2bt.png)

![12](https://www.elecrow.com/wiki/images/thumb/e/ec/Receive.jpg/250px-Receive.jpg)

Notice:you can also send data to your phone.

