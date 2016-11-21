#Background Knowledge

- Interface , Implementation
- OOP Encapsulation
- In iOS , event driven is the basic (no matter system components or UI components) , it listened to event and decide  what App should do next ?

1. User touch the screen
+ Touch event driven
+ Finger leave the screen "Touch Up Inside" event trigger
+ call event relative method (e.g : showMessage() in View Controller)
+ apply UIAlertController , show msg on screen

#What is exactly inside the method ?

- What is method ? -> Every object has its specific task , these features implement by code , called method
- use import // to get butter framework (e.g. UIKit)
- use @IBAction // to public to the method to Interface constructor => connect interface constructor and interface object
- use func to declare a method (fund fund_name (parameters...))
- In iOS we don't need to start form o to 1 , just apply iOS SDK (class) , , also called framework
- UIKit supply lots of framework , App user interface class (in this case we use UIAlertController object)
- In swift we use dot notation to call method...

- Press Option => you can check more info
- self (reference to the current instance) , but keyword self is depend ....

#Why interface constructor related to View Controller 

- Identity Inspector > Custom Class

#What is exactly run doing in the background?

- Compile , Package , Run ...
- Compile > iOS can only read "Machine Code" , Swift -> Machine code , we called compile
- Package > Source Code + (resource , graph, text , voice ) => Build
- Run > launch simulator and load your app in
