##Simplified Lua API Wiki
#Overview
The Simplified Lua Api (abreged SLA) is a simple, lightweight, and object oriented cross-plateforme library write in C++ and fork of the API C provide by Lua that allow user to manipulate Lua Script with any effort, just call one function, and make whatever you want.
You can customizable SLA to add more functions to it, directly by using Lua API C.

With SLA, you can:
* Get the value of global variable (including string, table, int)
* Call a lua function
* Send parameters to a lua function
* Make complex lua operation, directly by writing lua code and execute it.

Because the SLA is very easy to use, all How-to will be displayed here.

### Use SLA in a project
For use SLA in your project, just download all .h and cpp files, link it to your compiler and don't forget to 
add this line to your cpp file: `#include "sla.h"`
Before use SLA, you need first to create a execution context, you must provide your lua file to SLA, and after that, SLA will working on it. As you can see below:

`

    string file_path = "/path/to/your/lua/file.lua";

    Sla* context = new Sla(file_path); // create execution context

    // Make all what you want...
`


### Get the value of a global variable

SLA provide 2 functions to get the value of a global lua variable.
* Sla::getInt(string varname)
* Sla::getStr(string varname)

getInt() allow you to get the value of a global lua variable, that contain a number.

getStr() allow you to get the value of a global lua variable, that contain a string.

For use its, you just have to pass the name of the global variable in parameter. The function will return the value of the variable. As you can see in the example below

Assuming we have this lua file:

`nb1 = 55`

`str = "Some characters..."`

And this cpp file:

`int val = context->getInt("nb1"); // val = 55 `

`string val2 = context->getStr("str"); // val2 = "Some characters..."`

### Call a lua function

To call a lua function, you just have to use: Sla::call() and pass the name of your function.
Example:

`context->call("name_of_the_function");`
