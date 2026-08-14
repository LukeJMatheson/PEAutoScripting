# PEAutoScripting
A high-speed programmable embedded runtime-compiled scripting language for .NET applications.

### Contents
1. PEAutoScript
2. Programmable API
3. PEAutoScriptCodeProvider
4. Variable Substitution Order

## PEAutoScript
###### public class PEAutoScript

The core of the PEAutoScripting environment.\
Comes complete with system commands for debugging, setting variables, and flow control.\
All variable values are strings.\
Many compiler errors await operator type mismatches and other discrepancies.

`//` → Line comments can go everywhere, including after code on the same line, except on `#echo` lines.

`#exit` → Exits the current script.

`#echo` → Displays messages to the standard output stream.\
— `#echo Hello.` → Output: `Hello.`\
— `#echo.Hello.` → Output: `Hello.`

`#set` → Sets a variable value to a string or number.\
Variables are written into values like so: `"%var_name%"`\
— `#set name "Value"`\
— `#set name "Value" + " Value 2"` One operation is allowed per `#set`.\
— `#set name2 "%name%" + " Value 3"` Substituted variable values at runtime.\
— `#set i "42"` or `#set i "40" + "2"`\
— Set expressions support: `+`, `-`, `*`, `/`, `^`, `|`, `&`, `&<<`, `&>>`.\
— `~` → Can be applied to the number value being set: `#set i "9" & "~1"`.\
— `&<<` and `&>>` → Sets the bit index. (`#set i "1" &<< "1" // = 2`) Cannot be used if right side is using `~` operator.

`#if()` → Begins an if block. Must end with `#endif` and supports `#else` blocks.\
— The expression can be one of two; a defined conditional function, or a value check.\
— String value expressions support: `==`, `!=`.\
— Number value expressions support: `==`, `!=`, `<=`, `>=`, `<`, `>`, `|`, `&`, `&<<`.\
— `&<<` → Checks the bit index instead of the value.\
— `#if("8" == "3")` or `#if("%i%" &<< "2")` → Expressions.\
— `#if(YourDefinedCondition())` or `#if(Cond("Arg1", "Arg2"))` → Conditional functions.

`#forloop()` → Iterates a block of code the specified number of times. Can be zero to skip. Block must end with `#endforloop`.\
— `#forloop(3)` → Run the loop 3 times. Must be a compile-time raw number.\
— Supports: `#continue`, `#break`, `#breakall`.\
— `#breakall` → Breaks all current loops. Just what every language should have.\
— Gives access to the iterator variable and is written into values like so: `"%%i"`\
— The iterator always refers to the current most nested `#forloop`. You can `#set` variables to save parent loop iterator values.

`:label` / `#goto` → Uses raw, unquoted string names. → `#goto label`\
— Beware jumping into `#forloops`. Jumping into does not begin the loop iterator on that pass. Jumping out does not break.\
— Can be used as "while loops" where the number of executions is not known beforehand.

Every script, whether standalone or a module function, accepts any number of string arguments.\
Script arguments are written into values like so: `"%~0"` (First), `"%~1"` (Second), `"%~2"` (Third), etc.

## Programmable API
###### DefineAction, DefineCondition

This is what the scripting is all about. Put your own API into a script to make it do that you want.\
DefineAction is all of your API. DefineCondition is for optional conditional checks for `#if` statements.
Now it's fun!

## PEAutoScriptCodeProvider
###### public class PEAutoScriptCodeProvider

Why settle for one script?\
You can use this class to compile your sources to a new instance of the PEAutoScriptAssembly object.\
The constructor for PEAutoScriptCodeProvider takes a root PEAutoScript instance which you have already created your API in.\
Variables are global and shared, and the root PEAutoScript instance and the PEAutoScriptAssembly instance both allow access to the entire script engine variables.\
The root PEAutoScript instance passed to the PEAutoScriptCodeProvider instance ensures all script functions can call your API.

```
module Module1;

function FunctionName
  // Your script code.
endfunction;

module Module2;

function FunctionName
  // Your script code.
endfunction;
```

Modules can be written within a single file or string, each module declaration beginning the new module, or in many sources.\
One compilation occurs with all sources passed in that one time.\
Going beyond a standalone script in this way adds a new system command: `#call()`\
`#call()` allows the script to call assembly-wide functions, taking the module name, function name, and any arguments.

Write modules populated with functions, which are individual scripts, using simple function syntax.\
As stated above, when calling these script functions, they can take any number of string arguments.\
That includes using the special `#call()` command.

`#call("ModuleName", "FunctionName"[, args...])`

## Variable Substitution Order
###### 1. `#forloop %%i` → 2. `Script/Function args %~n` → 3. `%your_var%`

Variables can be mixed together. `#forloop %%i` could be used for args: `"%~%%i"`, `"%%~%%i%"`

### Conclusion

Be creative, have fun.\
If you want custom script objects, define the actions to create and use them.\
Your imagination is the limit.