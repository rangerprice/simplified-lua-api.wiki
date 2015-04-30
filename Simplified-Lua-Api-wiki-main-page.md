##Simplified Lua API Wiki
#Overview
The Simplified Lua Api (abreged SLA) is a simple, lightweight, and object oriented cross-plateform library written in C++ and forked from the C API provided by Lua that allows the user to manipulate Lua Scripts easly. Just call one function, and do whatever you want.
You can customize SLA to add more functions, directly using Lua C API.

With SLA, you can:
* Get the value of a global variable (including string, table, int)
* Call a lua function
* Send parameters to a lua function
* Make complex lua operations, directly write lua code and execute it.

Because the SLA is very easy to use. All How-to will be displayed here.

### Use SLA in a project
To use SLA in your project, just download all .h and cpp files, link them to your compiler and don't forget to
add this line to your cpp file: `#include "sla.h"`
Before using SLA, you first need to create an execution context. You must provide your lua file to SLA. Once done, SLA will work on it. As you can see below:

`

    string file_path = "/path/to/your/lua/file.lua";

    Sla* context = new Sla(file_path); // create execution context

    // Make all what you want...

`


### Get the value of a global variable

SLA provides 2 functions to get the value of a global lua variable.
* Sla::getInt(string varname)
* Sla::getStr(string varname)

getInt() allows you to get the value of a global lua variable, that contains a number.

getStr() allows you to get the value of a global lua variable, that contains a string.

To use those functions, you just have to pass the name of the global variable in parameter. The function will return the value of the variable. As you can see in the example below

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
