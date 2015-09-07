##Simplified Lua API Wiki
#Overview
The Simplified Lua Api (abreged SLA) is a hight level library written in C++14 that add many abstraction layer  to the C API provided by Lua, resulting in a hight level interface alternative to the low level C API.
You can customize SLA to add more functions, directly using Lua C API.

With SLA, you can:
* Get the value of a global variable (including string, table, int)
* Call a lua function
* Send parameters to a lua function
* Make complex lua operations, directly by writing lua code and execute it.

Because the SLA is very easy to use. All How-to will be displayed here.

### Use SLA in a project
To use SLA in your project, just download all .h and cpp files, link them to your compiler and don't forget to
add this line to your cpp file: `#include "sla.h"`
Before using SLA, you first need to create an execution context. Use `open()` or the overloaded sla constructor(that use `open()`) to do it. `open()` takes two parameter, the first argument is a path to a lua file. The second argument is a bool that indicate to sla, whether or not open all the standard lua libraries. The second argument have a default value: true.  

`   
    
    const string file_path = "/path/to/your/lua/file.lua";
    
    Sla* context = new Sla(file_path); // create execution context and open all the default libraries
    context->open(file_path); // same as above  
    context->open(file_path, false) // same as above, but open any standard lua libraries.
    Sla* context = new Sla(file_path, false); // same as above
`


### Get the value of a global variable

Sla provides one member function to get the value of a global lua variable.
* get(const std::string & varname);

Assuming we have this lua file:

    var = "Banana :hap: "
    var2 = {"lemon", "apple", "tangerine", "orange", "pineapple"}
    var3 = 55
    var4 = 55.55

    function printThis(data) 
	print(data)

	return "yes", "Hello ! ", "success !"
    end

This is a way to get the value of a global variable 

	cout << context->get("var") << endl; // print "Banana :hap:"
	cout << context->get("var2", 4) << endl; // access to the lua global table var2 at key 4 and print "orange" 
	cout << context->get("var2", 1) << endl; // access to the lua global table var2 at key 1 and print "lemon" 
	cout << context->get("var2", 5) << endl; // access to the lua global table var2 at key 5 and print "pineapple" 
	cout << context->get("var3") << endl; // print 55
	cout << context->get("var4") << endl; // print 55.55

### Call a lua function

To call a lua function, Sla provide the `call()` member function. 
* call(const std::string & fname, ...);

The first argument of call() take a string representing the name of the global lua function to call.
And the second parameter, a list of argument that will be passed to the lua function.
A parameter must have the following conditions:
* The parameter must be a std::pair object.
* The first value of the std::pair must be the value of the parameter
* The second value of the std::pair must be of type: SlaCore::DataType.

		enum class DataType {
			INT, 
			NUM, 
			STR, 
			BOOL, 
			NIL, 
			FUNC // not yet implemented
		};



Example:

	const pair<const string, SlaCore::DataType> p1 = make_pair("Hello World !", SlaCore::DataType::STR); // a string parameter
	const pair<const int, SlaCore::DataType> p2 = make_pair(55, SlaCore::DataType::INT); // a integer parameter
	const pair<const bool, SlaCore::DataType> p3 = make_pair(true, SlaCore::DataType::BOOL); // a boolean parameter
	const pair<const void*, SlaCore::DataType> p4 = make_pair(nullptr, SlaCore::DataType::NIL); // a nil(NULL) parameter
	//...

	context->call("printThis", p1); // print "Hello World !" 


### Lua code execution

You can execute lua code using `exec()` member function.

`	context->exec("print('Hello World !')"); // print "Hello World !"`


### Sla internal architecture

To customize sla, you need to implement low level features and internal sla mechanism in SlaCore.hpp and SlaCore.cpp, then add member functions in Sla.hpp and Sla.cpp that use low level features of SlaCore.hpp and that provide basic hight level interface for the user.

In header directory are stored the headers of SlaCore and Sla.
In src directory are stored all `.cpp` of Slacore and Sla
And in template directory are stored all template files needed by SlaCore and Sla.