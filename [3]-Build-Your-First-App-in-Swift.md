

# The first Program for beginner "Hello World"

1. Create a new Xcode project
+ iOS > Application > Single View Controller > Next
+ Product Name > Your App's name
+ Organization Name 
+ Company Identifier > edu.self , or your own domain name
+ Bundle Identifier > This is the only tag , that you send your App to App store to Submittal , You don't have to input this value , Xcode will generate for you.
+ Language > Swift or Objective-C
+ Device > iPhone
+ Use Core Data > for default "No" , we will talk about it later
+ Include Unit Tests > for default "No" , we will talk about it later
+ Include UI Tests > for default "No" , we will talk about it later
+ Source Control > for default "No" , we will talk about it later

#Xcode workshop

- on the left > Project Navigator > you can find all of your file here
- in the middle > Edit Area
- on the right > Utility Area
- the bottom > Debug Area

#Execute your App

- Simulator > Run > Stop
- Window > Scale or (CMD + 2 / CMD +3 )

#Apply Storyboard

- Main.storyboard
- Interface Builder > support transition
- We don't need to type any code , we can apply it , coz the Single View Application Template include scene
- container view (store : button , label , ...)
- Document Outline View (easily select object you need)

#Size Classes

- support on iOS8 , inorder tro (developer has uniform storyboard to build App UI, can support both iPhone and iPad -> for universal App )
- Before the size Classes tech , you have to build two storyboard to support iPhone and iPad.
- File Inspector > Inference Builder Document > Use Size Classes 
- View > Utilities > Show File Inspector
- Select iPhone and click Disabled Size Classes

#Add Button on storyboard

- Object Library > and drag component to one of the UI controller
- Rename the button
- iOS's beauty is perfectly separate code(.swift) and UI(storyboard) , you don't even type one line of the code , you can design the UI

#Coding to make the button alive

- Project Navigator > View Controller .swift > 
- Objective-C (.h and .m) ; for swift we can use (.swift) to combine all the class info in it

#Combine UI and Code

- press Ctrl and press button at the same time and drag it into code(View Controller)

#Change your components attributes

- Attributes Inspector
 
  