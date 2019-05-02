# Intro
The Wiki aims to give more information about specific behaviour and design pattern chosen.

# UML Class Diagram
![UML Class Diagram](https://github.com/twpZero/pycrawl/raw/master/Pycrawl-ClassDiagram-draw.io.png)

# Behaviour
The `NewsParser` only works with **"a" Tags**, collecting *href* and link's *text data*.  
----The *href* is reffered as **link** and *data* is parsed as **words**

The `Engine` associate each **word** with the matching **links**,  
and keep the count of apparitions of the **word** to *compute trends*.  

# Design Pattern
[[Strategy](http://www.goprod.bouhours.net/?page=pattern&pat_id=21)]  
The `ConsoleDisplay` can be used as an **Interface**/**Parent**.  
You can choose the `Display` object to use as a *Param* in the Observer constructor.  

[[Strategy](http://www.goprod.bouhours.net/?page=pattern&pat_id=21)]  
The `NewsParser` inherits from the `HTMLParser` and defines what tag you want to parse and how.  

[[Observer](http://www.goprod.bouhours.net/?page=pattern&pat_id=16)]  
The `Observer` Class aim to display *only relevant information*.  
Just `register` what you're following, and then call the `notify` method.   

