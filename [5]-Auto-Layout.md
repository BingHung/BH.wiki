# Why Auto Layout ? > adaptive user interface

* constraint-based layout system - self adjustment UI (according to monitor size and orientation)
* After iPhone 6 release , there are many monitor sizes (3.4 / 4 / 4.7 / 5.5)
* Auto Layout support various kind of resolution
* Auto Layout can be applied start from Xcode6

* portrait / landscape
 * Hardware > Rotate (Left / Right)
 * CMD + <- ->

# Why is Points not Pixels

* after iPhone 4 > retina monitor > resolution double

# Constraints

* The basic layout condition for Auto Layout
 * e.g. :horizontal middle
 * e.g. :vertical middle

*   Main.storyboard > File Inspector > Size Classes > Enable > View controller become freedom's canvas 

# Xcode define two Auto Layout's method

* Auto Layout menu
 * Align
 * Pin
 * Issues
 * Stack
* Ctrl + Drag

# You can see all the constraints in Document Outline 
# You can also observe the constraints by Size Inspector
* If the constraints are clear , there is the blue line on it
* If the constraints are blure (Auto Layout Issue) , there is the orange line

# Preview by Storyboard
* View > Navigator > Hide Navigator or CMD +0 
* Assistant Editor > + (left buttom corner)

# Bottom Layout Guide / Top Layout Guide
# Attributes Inspector > relation / constant / priority