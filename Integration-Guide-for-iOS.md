> Building an application using the Orange iOS opensource OCast SDK
> 
> V 0.2.0, November 2017
> 

## Introduction

This manual shows how to build a cast sender application for iOS using the Orange OCast SDK for iOS. The API exposed by the Orange OCast SDK is further referenced as **OCast API** in this document. All sample codes in this manual are shown in **Swift** for convenience.


#### Orange OCast SDK
The Orange OCast SDK provides all API methods to implement cast applications. A full Ocast API description is published at [https://orange-opensource.github.io/OCast-iOS/](https://orange-opensource.github.io/OCast-iOS/). Both Objective C and Swift applications may use the Orange OCast SDK.

#### Example
The **Example** software is provided as an easy to follow sample code that demonstrates the main steps to build your own cast application. In order to have the Example application work, you'll either need a stick or our simulator [(see OCast-DongleTV-JS for more details)] (https://github.com/Orange-OpenSource/OCast-DongleTV-JS).

#### Contents
This manual covers the details of the typical execution flow for a cast application:

- Driver configuration
- Scan for devices
- Select device
- Launch application
- Handle Media channel

## Driver configuration
The OCast software comes without driver configuration.  However, a default driver is available for you to download. [(see OCastReferenceDriver-iOS for more details)] (https://github.com/Orange-OpenSource/OCastReferenceDriver-iOS).

This default driver is referenced as **Reference driver**. It allows the cast application to connect to the default web application running on an Orange compatible stick or on the simulator.

To use this driver just add `pod 'OCastReferenceDriver'` in your podfile.

If the cast application needs to connect to another piece of hardware then a new driver needs to be written.
Should you need to write such a driver, please refer to our Driver Implementation Guide (DIG) for more details.

#### Driver registration
A driver needs to be registered for the SDK to know how to communicate with a stick or the simulator.
A driver is referenced by a string based name. This name must match the manufacturer's name provided in the DIAL discovery process. You also need to specify the factory instance that is in charge of building the driver instance.

Here is how to register the **Reference Driver**:


```
   if !DeviceManager.registerDriver(forName: ReferenceDriver.manufacturer, factory: ReferenceDriverFactory.sharedInstance) {
            return
   }
```

## Scan for devices
In this step, the sender application searches the WiFi network for cast receiver devices such as the Orange sticks, our simulator or any other compatible devices. This involves defining the type of device, instantiating a device discovery controller and starting the scan. As devices are discovered, the discovery controller notifies the application via the `DeviceDiscoveryProtocol` protocol.

#### Type of device
A device is defined with a **search target** as defined by the SSDP protocol. You need to tell the DeviceDiscovery controller which **search target** it needs to discover.  Once a device is discovered, this device description is sent to the application using the `Device` object.


The sample code below starts a discovery process for devices that match the **search target** as defined in the **Reference driver**.

```
// Your class needs to conform to the DeviceDiscoveryProtocol protocol
class MainVC: UIViewController, DeviceDiscoveryProtocol {

// Initialize a DeviceDiscovery object
	let referenceST = ReferenceDriver.searchTarget
    deviceDiscovery = DeviceDiscovery.init(for: self, forTargets: [referenceST])
        
// Start the discovery process
    guard deviceDiscovery.start() else {
       return
    }
    
    ...
}
```

After scanning begins, cast applications will be notified when devices are discovered or go offline thanks to the `DeviceDiscoveryProtocol` protocol.

```
func onDeviceAdded(from deviceDiscovery: DeviceDiscovery, forDevice device: Device) {
	//  A device has been discovered. 
}
    
func onDeviceRemoved(from deviceDiscovery: DeviceDiscovery, forDevice device: Device) {
	//  The device went offline. 
}
```    


## Select device
Once the user has selected a device, you can connect to it. Start by creating a device manager and give it the selected device. This device manager is used to get an application controller which provides means to control the web application available on the device. A web application is referenced by a string based name. For instance, the web application available on the simulator is set to **"Orange-DefaultReceiver-DEV"**.

```    

// Your class needs to conform to the DeviceManagerProtocol protocol
class MainVC: UIViewController, DeviceDiscoveryProtocol, DeviceManagerProtocol {
	let deviceMgr: DeviceManager
	let selectedDevice: Device
	let appController: ApplicationController 
	let applicationName =  "Orange-DefaultReceiver-DEV"

	...
	
// Let the user of the application select the appropriate device
	selectedDevice = getSelectedDevice()

	...

		
// Create a device manager for the selectedDevice
	deviceMgr = DeviceManager (from: self, with: selectedDevice, withCertificateInfo: nil)

// Get an application controller for the web application defined in the simulator
	deviceMgr.getApplicationController(
				for: applicationName,
				onSuccess: {response in 
       				self.appController = response
	     		},
       		
       		onError: {...}
   	)             
 
```    

## Launch application

We now have an **applicationController** for the web application available on the device. The next step is to start this application. Note that there are cases where this web application is already running on the stick. Depending on the current application use case, you may want to simply join this application or to restart it from scratch.

For the first case, use the `join()` method. For the second case, use the `start()` method. 

Note:  If you decide to join a web application which is not already running on the device, the `join()` method will fail.

Here is how to start a wab application from scratch:

```
 func startApplication () {
        
 	appController!.start(
   		onSuccess: { _ in
   			print ("-> Web application START is OK.")
       },
                        
       onError: { error in
       		print("-> Web application FAILED to start.")
       }
    )
}

```


## Handle Media channel
Media channels provide the means by which your sender application controls the playback on the receiver. You can also define custom channels to send custom messages to the receiver. Each type of channel is defined by a `service`.

**Warning:** The maximum payload size you may send over to the stick is limited to **4096** bytes.

#### Media control channel
The media control channel plays, pauses, seeks, and stops the media on a receiver application. The media channel service is set to `org.ocast.media`. This name is reserved and must not be used for custom channel naming.

To use a media channel you must create an instance of a `MediaController` thanks to the `ApplicationController`. 

Here is how: 

`mediaController = appController.getMediaController(for: self)`

After you created the mediaController, you can benfit from the default media commands such as play, pause and stop. See `MediaController` object for more details.


#### Custom channel
A cast application may need to send commands that are not available thru the media control channel. In this case it needs to create a custom channel that conforms to the  `DataStreamable` protocol and that is identified by a specific `service`. The web application available on the simulator provides a basic custom channel named `org.ocast.custom`. 

**Note:** The message sent over a custom channel must be in the form of a **`[String : Any]`** dictionary. Received custom messages match the same type.

``` 

// This object must conform to the DataStreamable protocol
final class CustomStream : DataStreamable {

    //MARK: - DataStreamable: variable definition

	// Set the name of the service which handles this custom channel.
	// We set below the service available on the simulator.
    let serviceId = "org.ocast.custom" 

	// The DataStreamable protocol needs this declaration here. Don't do anything else with this.
    var messageSender: MessagerSender?

    
    //MARK: - DataStreamable: methods

    func onMessage(data: [String:Any]){
        print("-> CustomStream class received asynchronous data: \(data)")
    }

    func sendCustomMessageHelloWorld() {

        let myMessage: [String : Any] = ["command":"Hello world !","cmd_id":0, "url":"http://myWeb/myPage.htm"]

        sendMessage(with: myMessage, onSuccess: gotSuccess(data:), onError: gotError(error:))
    }

    func gotSuccess (data: [String:Any]?) {
        ...
    }

    func gotError (error: NSError?) {
        ...
    }
}

```

One more step to get this CustomStream up and running: you need to register it with the ApplicationManager associated to the web application.

```
 // Create a CustomStream class implementing the DataStremable protocol
   customStream = CustomStream() 

   // Register it so the application manager knows how to handle it.
   applicationController.manageStream(for: customStream) 

```

You're now all set and you can use the specific CustomStream methods to control the web application.

```
 // Send the hello world custom message
   customStream.sendCustomMessageHelloWorld()
```




## The Example sample code

The Example project aims at demonstrating the basic instruction set of the Orange OCast SDK to help you get started.

Here are the main functionalities of the Example project:

```
- Wifi connection to the receiver 

- Application stop and restart

- Audio cast Play/Pause/Stop

- Video cast Play/Pause/Stop

- Image cast

- Volume control

- Time seek management

- Media tracks management

- Custom messages handling
```

The Example sample code brings you one implementation per programming language: one for Swift (See OcastExample-Swift target) and one for Objective-C (See OCastExample-ObjC target). Eventhough the Swift implementation of the Example project shows a more extensive usage of the OCast API, there is no API usage limitation for a standard Objective-C application.


## OpenSource libraries
The OCast SDK uses the following open source libraries:

- CocoaAsyncSocket: https://github.com/robbiehanson/CocoaAsyncSocket
- SocketRocket: https://github.com/square/SocketRocket
