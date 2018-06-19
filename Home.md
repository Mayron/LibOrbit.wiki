## 1: About LibObjectLua

* LibObjectLua is a framework intended on making object-oriented programming easier for Lua developers. 
* You can create classes and call them to instantiate new instances/objects modeled from those classes.
* You can create interfaces that enforce functions to be implemented by classes.
* You can enforce strict typing rules to class and interface function parameters and return values. 
* Each class can inherit from at most one parent class. All classes either directly, or indirectly, inherit from the Object class.
* There are many useful Object functions that all classes inherit and can use.
* You can create and export packages, and import packages or separate classes and interfaces.
* There are many classes that can be imported from the framework, including a collections framework (similar to Java).
* Eventually, more classes will be created and added to the framework.

### 1.1: NOTE:
There is a Test.lua file to see other working examples of how to use the Library!

## 2: Creating a Class

`local LibObjectLua = LibStub:GetLibrary("LibObjectLua");`

`local MyPackage = LibObjectLua:CreatePackage("MyPackage");`

`local MyClass = MyPackage:CreateClass("MyClass");`

`function MyClass:Print(private, message)`
    `print(message);`
`end`

`function MyClass.Static:Foo()`
    `print("This is a static (non-instance) function!");`
`end`

`local Instance = MyClass();`
`Instance:Print("Hello, World!");`

Line 3 creates a new package. This package is only available to the developer until they choose to export it. All entities (classes and interfaces) are created using the package object and can be found inside the package. This will be explained later.

Line 5 creates a new class with the class name "MyClass". No parent was assigned to it (2nd argument), so it directly inherits from the Object class. It does not implement an interface (3rd argument).

Line 7 declares an instance function for this class. It cannot be called directly from the class. It can only be called from an instance of the class. The first argument is automatically given to the function by LibObjectLua when called. This is the instance's private data that can only be accessed when inside the function body (unless giving explicit access by the developer, usually through getters and setters).

Line 11 shows how to create a static class function. These functions can and should be called directly from the Class table rather than from a class instance.

Line 15 demonstrates how to create an instance from a class; you simply call the class like you would a function.

You may have noticed that line 14 calls the Print method with one string argument. This is passed as the 2nd argument to MyClass.Print declaration because the first argument is always the instance's private data.

## 3: Getters and Setters

`local LibObjectLua = LibStub:GetLibrary("LibObjectLua");`
`local MyPackage = LibObjectLua:CreatePackage("MyPackage");`

`local MyClass = MyPackage:CreateClass("MyClass");`

`function MyClass:GetTimeRemaining(private)`
    `return private.timeRemaining;`
`end`

`function MyClass:SetTimeRemaining(private, timeRemaining)`
    `private.timeRemaining = timeRemaining;`
`end`

`local Instance = MyClass();`
`Instance:SetTimeRemaining(60);`
`local timeRemaining = Instance:GetTimeRemaining();`

Instance private data is passed in as the first argument to any instance (non-static) function call. This data is only accessible from within the function body unless it is made explicitly accessible by the developer who created the class. This can be achieved using getter and setter functions as shown in the example
above. An external value is passed to the setter function (SetTimeRemaining) on line 15 and can be retrieved using a getter function as shown on line 16. This technique can help to prevent outside interference against important class logic.

## 4: Function Definitions

This feature can help enforce strict rules upon your defined classes to ensure that parameter arguments and return values of class functions are the expected variable types. Note that including strict typing is completely optional.

Using the same example from the previous section, we can improve on this by adding some strict typing rules/definitions to the SetTimeRemaining instance function:

`local LibObjectLua = LibStub:GetLibrary("LibObjectLua");`
`local MyPackage = LibObjectLua:CreatePackage("MyPackage");`

`local MyClass = MyPackage:CreateClass("MyClass");`

`function MyClass:GetTimeRemaining(private)`
    `return private.timeRemaining;`
`end`

`MyPackage:DefineParams("number");`
`MyPackage:DefineReturns("number");`
`function MyClass:SetTimeRemaining(private, timeRemaining)`
    `private.timeRemaining = timeRemaining;`
`end`

`local Instance = MyClass();`
`Instance:SetTimeRemaining(60);`
`local timeRemaining = Instance:GetTimeRemaining();`

A package contains information relating to classes and function definitions, therefore declaring parameter and return value types must be done using the package object.

Lines 10 and 11 must be included straight before declaring the function, otherwise, the instructions for strict typing will not be set to the correct function definition. However, as mentioned previously, you can also choose to not include the definition calls at all as enabling strict typing of parameters and return values is optional. The first argument (the private instance data) can be ignored when creating strict typing definitions. Line 10 states that the first argument passed to the SetTimeRemaining function must be of type "number", which in this case it is. [I]Any[/I] developer using the class must comply with this enforced rule. Line 11 states that the return value must be of type "number". The developer who created the class must comply with his own promise by returning a string value.

You can also declare that any value should be returned, as long as it is not nil:

`MyPackage:DefineParams("any");`
`MyPackage:DefineReturns("any");`
`function MyClass:SetTimeRemaining(private, timeRemaining)`
    `private.timeRemaining = timeRemaining;`
`end`

In this case, the return value and first argument can be a table, number, string, boolean or function, but not nil.

### 4.1: Optional Function Parameters and Return Types

Additionally, you can declare optional parameter arguments and return values by adding a question mark("?") character in front of the definition type. 
However, [I]they must be declared at the end of the declaration list[/I] after any non-optional definitions:

[highlight="Lua"]
MyPackage:DefineParams("string", "number", "?table");
MyPackage:DefineReturns("any", "function", "?boolean");
[/highlight]

[SIZE="3"][B][COLOR="DeepSkyBlue"]4.2: Object and Widget Names as Function Parameters and Return Types[/COLOR][/B][/SIZE]

Because all objects inherit the "GetObjectType()" function from the Object class, you can also validate parameter and return values to check whether or not
they are of a certain class type:

`MyPackage:DefineParams("Frame", "Button", "?MySlider");`
`MyPackage:DefineReturns("IHandler", "MyClass", "?SomeWidget");`

## 5: Exporting a Package

Entities (such as classes and interfaces) do not need to be exported. These are created from a package and are automatically added to the package. You should only be exporting packages. By default, packages are not made available outside of the file they are created in. To export a package, you need to supply a namespace. A namespace is similar to a key. It is used to locate a package during the import process.

You can export in 2 ways. Using the libraries Export function directly, or when creating the package by supplying the namespace as the 2nd argument instead:

`local LibObjectLua = LibStub:GetLibrary("LibObjectLua");`
`local MyPackage = LibObjectLua:CreatePackage("MyPackage");`
`LibObjectLua:Export(MyPackage, "RootPackage.AnotherPackage");`

`local LibObjectLua = LibStub:GetLibrary("LibObjectLua");`
`local MyPackage = LibObjectLua:CreatePackage("MyPackage", "RootPackage.AnotherPackage");`

In this example, both "RootPackage" and "AnotherPackage" are other packages, where "AnotherPackage" is a sub-package of "RootPackage". Both of these packages do _not_ have to be explicitly created using the CreatePackage function; instead, these are both created during the exporting process.
"MyPackage" is now a sub-package of "AnotherPackage".

If a developer wanted to create a class that inherits "MyParent" from another file where no reference to "MyParent" exists, they would either need to supply the full namespace:

`local MyChild = MyPackage:CreateClass("MyChild", "MyPackage.MyClasses.MyParent");`

Or, import it first using the full namespace and then including the parent class directly to the 2nd argument:

`local MyParent = LibObjectLua:Import("MyPackage.MyClasses.MyParent");`
`local MyChild = MyPackage:CreateClass("MyChild", MyParent);`

## 6: Importing Packages or Entities

Unlike the Export function, the Import function can import not just another package with a valid namespace (a package that has previously been exported will have been assigned a namespace), but it can also import a single entity (a class or interface).

`-- File 1:`
`local LibObjectLua = LibStub:GetLibrary("LibObjectLua");`
`local MyPackage = LibObjectLua:CreatePackage("MyPackage");`
`LibObjectLua:Export(MyPackage, "MyAddOn.Widgets");`

`local CheckButton = MyPackage:CreateClass("CheckButton");`
`local Button = MyPackage:CreateClass("Button");`
`local Slider = MyPackage:CreateClass("Slider");`
`local TextArea = MyPackage:CreateClass("TextArea");`
`local FontString = MyPackage:CreateClass("FontString");`
`local Animator = MyPackage:CreateClass("Animator");`

`-- File 2:`
`local CheckButton = LibObjectLua:Import("MyAddOn.Widgets.MyPackage.CheckButton");`

`local WidgetsPackage =  LibObjectLua:Import("MyAddOn.Widgets.MyPackage");`
`local Button = WidgetsPackage:Get("Button");`
`local Slider = WidgetsPackage:Get("Slider");`
`local TextArea = WidgetsPackage:Get("TextArea");`
`local FontString = WidgetsPackage:Get("FontString");`
`local Animator = WidgetsPackage:Get("Animator");`

Line 14 shows how you can import just one entity. 
Lines 16 - 21 show how you can import an entire package and then use the Package's Get function to retrieve individual entities. You can also create new entities to be added to the package that you have imported.

## 7: Creating an Interface

Interfaces can be a great way of specifying rules/patterns for a system. Interfaces cannot inherit or implement other entities. "MyPackage:CreateInterface()", therefore, only takes one argument: the interfaces name. Interfaces, like classes, can be both exported and imported.

`local LibObjectLua = LibStub:GetLibrary("LibObjectLua");`
`local MyPackage = LibObjectLua:CreatePackage("MyPackage");`

`local IEventHandler = MyPackage:CreateInterface("IEventHandler");`

`MyPackage:DefineParams("string", "function");`
`MyPackage:DefineReturns("boolean");`
`function IEventHandler:Register(eventName, func) end`

`function IEventHandler:Execute() end`

`local Frame = MyPackage:CreateClass("Frame", nil, IEventHandler);`

`MyPackage:Implements("Register");`
`function Frame:Register(private, eventName, func)`
    `-- do stuff`
    `return true;`
`end`

`MyPackage:Implements("Execute");`
`function Frame:Execute(private)`
    `-- do stuff`
`end`

`local myFrame = Frame();`

`myFrame:Register("PLAYER_ENTERING_WORLD", function() `
    `print("Hello, World!") `
`end);`

Lines 8 and 10 show 2 interface functions being created. Interface functions do not, and should not, have any function body code used for implementation.
Instead, classes that are declared as "implementing the interface" must supply the function's implementation.

Lines 14 and 20 show how to declare that you're implementing an interface function using "MyPackage:Implements('functionName')". Just like defining strict typing rules for parameter argument and return value types, this must be included straight before defining the function. Defining the parameter argument and return value types yourself is not needed as the interface function definitions will be used instead. 

All functions must be implemented for each interface attached to the class. You cannot implement from 2 or more interfaces that share the same function name as this would cause a clash.

You can implement many interfaces, but only inherit from one parent class:

`local MyClass = MyPackage:CreateClass("MyClass", MyParent, IInterface1, IInterface2, IInterface3);`

## 8: Constructors and Destructors

A class can be assigned a constructor and a destructor. A constructor is a function that is called when an instance is first created from that class. A destructor is called either by the garbage collector if the reference for an instance ceases to exist, or by explicitly calling "Destroy()" on the instance.

`local LibObjectLua = LibStub:GetLibrary("LibObjectLua");`
`local MyPackage = LibObjectLua:CreatePackage("MyPackage");`

`local Parent = MyPackage:CreateClass("Parent"); `

`function Parent:Talk(private)`
    `print(private.Dialog);`
`end`

`function Parent:__Construct(private)`
    `private.Dialog = "I am a parent.";`
`end`

`local Child = MyPackage:CreateClass("Child", Parent);`

`function Child:__Construct(private)`
    `private.Dialog = "I am a child!";`
`end`

`function Child:__Destruct(private)`
    `private.Dialog = nil;`
    `print("Child object Destroyed!");`
`end`

`local child = Child();`

`child:Talk(); -- prints "I am a child!"`

`child:Destroy(); -- prints "Child object Destroyed!"`

The private instance data from the child object is passed to the parent function. This is why line 27 prints "I am a child!" and not "I am a parent.". __Construct and __Destruct do not need to be manually called. They are implicitly called by LibObjectLua when required.

## 9: Calling Parent Functions from a Child Instance

An important Object function is "Parent()". Using parent on an instance object, whose class has a parent class, will cause the parent function to be executed instead. This means that if a child and a parent class both have implementations of the same function (where both functions have the same key/name), the parent function will be called _and_ the private data sent to the function will be the original, child object.

`local LibObjectLua = LibStub:GetLibrary("LibObjectLua");`
`local MyPackage = LibObjectLua:CreatePackage("MyPackage");`

`local SuperParent = MyPackage:CreateClass("SuperParent");`
`local Parent = MyPackage:CreateClass("Parent", SuperParent);`
`local Child = MyPackage:CreateClass("Child", Parent);`
`local SuperChild = MyPackage:CreateClass("SuperChild", Child);`

`function SuperParent:Print(data)`
    `print(data.origin == "SuperChild");`
    `return "This is SuperParent!";`
`end`

`function Parent:Print(data)`
    `return "This is Parent!";`
`end`

`function Child:Print(data)`
    `return "This is Child!";`
`end`

`function SuperChild:Print(data)`
    `return "This is SuperChild!";`
`end`

`function SuperChild:__Construct(data)`
    `data.origin = "SuperChild";`
`end`

`local instance = SuperChild();`

`assert(instance:Print() == "This is SuperChild!");`
`assert(instance:Parent():Print() == "This is Child!");`
`assert(instance:Parent():Parent():Print() == "This is Parent!");`
`assert(instance:Parent():Parent():Parent():Print() == "This is SuperParent!");`

Line 10 will print "SuperChild", because line 35 passes the private instance data belonging to the SuperChild instance object, through the chain of "Parent()" calls, to the SuperParent class.

All of the assert functions in this example will not trigger an error. This shows that each function implementation is being called correctly.

## 10: Object Functions

As previously mentioned and demonstrated, classes are either assigned a parent class manually or are implicitly given the Object class as their default parent class. This means that all classes inherit from Object directly or indirectly (Object is the parent of the parent's, parent's class, etc...). Therefore, all Object functions can be used by all classes. 

Below is a list of all Object functions (without including the private instance data as the first argument):

`Object:GetObjectType()`

Returns the class name (string).

***

`Object:IsObjectType(objectName)`

@param objectName (string): The class or interface name.

Returns a boolean value indicating if the instance type is directly, or indirectly, the same type as the objectName supplied. If the class of the instance inherits from a parent (or a parent's parent, etc...), or implements an interface whose name is equal to the objectName argument, then the instance is said to be of that type and true will be returned.

***

`Object:Parent()`

Returns the parent class ready to be used with a parent function. Usually, you cannot call a non-static function on a class object, however the original private instance data from the instance object that called the Parent() function (or _chain of_ Parent() functions) is passed along to the final function call.

***

`Object:Equals(other)`

@param other (table): Another LibObjectLua class (or value).

Returns a boolean value indicating if two instances are equal. Two classes can be equal if all private data key and value pairs match regardless of whether the instance table references are different.

***

`Object:GetParentClass()`

Returns the Parent Class of the instance.

***

`Object:GetClass()`

Returns the Class of the instance.

***

`Object:Clone()`

Returns a new instance whose private data key and value pairs match the original, cloned instance.

Example:

`local Instance2 = Instance:Clone();`
`print(Instance:Equals(Instance2)); -- prints true`


[SIZE="4"][COLOR="Orange"]Object: Destroy()[/COLOR][/SIZE]
[QUOTE]
Removes all private instance data keys and calls the __Destruct function.
[/QUOTE]

[SIZE="3"][B][COLOR="DeepSkyBlue"]11: Other Package Functions not Previously Demonstrated[/COLOR][/B][/SIZE]

[SIZE="4"][COLOR="Orange"]Package:ProtectEntity(class)[/COLOR][/SIZE]
[QUOTE]
If you create a class or interface, you can mark it as protected. Protected entities cannot have functions re-assigned or modified.
[/QUOTE]

[SIZE="4"][COLOR="Orange"]Package:AddSubPackage(package)[/COLOR][/SIZE]
[QUOTE]
You can add a previously created package to as a sub-package to another package [I]without needing to export either of the packages[/I].
[/QUOTE]

[SIZE="4"][COLOR="Orange"]Package:ForEach(func)[/COLOR][/SIZE]
[QUOTE]
@param func (function): Apply a function to all entities found inside the package

Can be used to print all entity names using GetObjectType().
[/QUOTE]

[SIZE="4"][COLOR="Orange"]Package:Size()[/COLOR][/SIZE]
[QUOTE]
Returns the size of the package, i.e. the total number of items found inside the package.
[/QUOTE]

[SIZE="4"][COLOR="Orange"]Package:GetName()[/COLOR][/SIZE]
[QUOTE]
Returns the name of the package.
[/QUOTE]

[SIZE="3"][B][COLOR="DeepSkyBlue"]12: Other LibObjectLua Functions not Previously Demonstrated[/COLOR][/B][/SIZE]

[SIZE="4"][COLOR="Orange"]LibObjectLua:SetSilentErrors(silent)[/COLOR][/SIZE]
[QUOTE]
@param silent (boolean): LibObjectLua errors will be added to the error log if set to true, rather than being alerted in-game.
[/QUOTE]

[SIZE="4"][COLOR="Orange"]LibObjectLua:GetErrorLog()[/COLOR][/SIZE]
[QUOTE]
Returns the error log (table), consisting of all accomulated errors triggered while LibObjectLua was set to silent mode (LibObjectLua:SetSilentErrors()).
[/QUOTE]

[SIZE="4"][COLOR="Orange"]LibObjectLua:FlushErrorLog()[/COLOR][/SIZE]
[QUOTE]
Empties the error log.
[/QUOTE]

[SIZE="4"][COLOR="Orange"]LibObjectLua:GetNumErrors()[/COLOR][/SIZE]
[QUOTE]
Returns the number of errors collected.
[/QUOTE][/FONT][/SIZE]