The first section is a checklist to go through when you encounter an anomaly in your measurement. 
Think your code size is different than it should be? This is the place to go. 

1) Did you compile correctly? 
You may not think it's important, but it really is! How can Robocode give you an accurate codesize if it can't tell what's a variable and what's a method? If your compile fails, Robocode simply prints out the result of the last successful compile. So if you just deleted a massive class from your code for memory reasons, and you've weeded out every error caused except for that one small mistakenly instantiated variable, you'll still have that extra 500 bytes. 

2) Is it the only thing in its package?
Packages are not meant to be read as one user per package. _Every single file_ within a package is counted for codesize as part of a single Robot. Try compiling sitting duck, and you'll see what I mean. Over 4000 Bytes!?! Why?!? Oh, because **all java files and classes within a package are counted as one robot**. Keep your Robots separate, and you'll do better. 

The second, and final as of now, section in this page is a sort of billboard for code shrinking techniques. Feel free to post any you find here! 