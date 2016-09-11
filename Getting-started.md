Welcome to the RedshiftWheels wiki!

How to Setup:

**Step 1(only once):**
Get SCAR DIVI 3.41 from http://www.scar-divi.com/

**Step 2(only once):**
You have to use Firefox. I tried with Chrome, but Chrome and Redshift have alot of issues(regular crashes, etc), but SCAR works over picture recognition, sadly with Chrome and hardware acceleration active, SCAR only sees a black screen. Without hardware acceleration it would work under Chrome, but at least on my system, it gets painfully slow.

**Step 3 setting target:**
After you copied the code from SpinningWheels.scar to your SCAR and saved it, you need to select the target. Find the crosshair in the toolbar, click and drag it, until you see the red outline around the game.
![http://prnt.sc/cgocou for bigger image](http://image.prntscr.com/image/bc72345b01b7411da97febb273b0427f.png)

**Step 4 calibrating(only once):**
If SCAR looks for an image, you always try to minimize the search area, to do that, i worked with relative coordinates, but you have to edit the script a little bit, don't worry, you just need to do this once. First the wheel, where you click to get to both wheels. Aim for the center of it(a few pixels off shouldn't matter) and you will see the values in SCAR at the bottom, the first number is the x value and the second one the y value. Change the values for wheelx and wheely accordingly.
![](http://image.prntscr.com/image/884273f9ab904112a0ee8ae959cd85c7.png)
And you also need to do the same thing for the wheel, there you need to target the center of the X at the cost of one platinum wheel spin(a few pixels off shouldn't matter).
![](http://image.prntscr.com/image/4bb3cb64ef7046549ad8a3247df8d567.png)

**Step 5 learn your shortkeys:**
* Ctrl+Alt+r to start the script
* Ctrl+Alt+s to stop the script and
* Ctrl+Alt+a to pause the script

I tried to avoid loops, you cant exit without controlling your mouse, but to be sure, you should remember these shortkeys. Pausing a script can also help debugging, if something isn't working like it should.

**Step 6 Hope it works:**
Now you should be ready to go, you should disable rift invites while running the script, cause that can do ugly things while spinning. Choose your mode by changing it in the script at line 12, there is rift for the rift wheel and plat for the platinum wheel.  When starting the script, you should be on any page without an ad(initially, while spinning i never got an ad pop up). 