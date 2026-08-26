# Keywords
## `let`
Used to declare/define a variable

```
let n = 10;

let x;
let y;

x = 10;
y = 20;
```

## `func`
Used to define a function

```
func say(msg) {
  println(msg);
}

say("Great things are happening...");
```

## `return`

Used in a function to return a value

```
func format(user, msg) {
  return user + ": " + msg;
}

let str = format("mango", "says this");
println(str);
```

## `null`

null. falsy.

```
let x = 10;
println(x);
x = null;
println(x);

let save = load_save(1);
if (save)
  println("Save loaded!");
else
  println("Failed to load save.");
```

## `true` & `false`

boolean types

## `if` & `else`

```
func match(str1, str2) {
  if (str1 == str2)
    return true;

  return false;
}

let status = match("hello", "hello");
println(status);
```

## `while`

```
let i = 0;
while (i < 5) {
  println(i, "). Hello");
  i = i + 1;
}
```

## `for`

```
for (let i = 0; i < 5; i = i + 1) {
  println(i, "). Hello");
}
```

## `include`

includes other script files
```
include "test_module.sc";
include "/system/modules/vector.sc";

# call vector_2d defined in vector.sc
let vec = vector_2d(1.0, 1.0);
```

## `delete`

Deletes definitions (e.g., variables & functions) from unscoped environment.
Meaning, previous reachable definitions can be deleted.
```
let name = "Sudo";

func greet(name) {
  println("Hi, ", name, "!");
}

greet(name);

delete greet;
delete name;

greet(name);
```

# Comments

## Single line

starts with `#` and terminated by newline (`\n`)

```
print("Hello");
# print(" world");
println("!");
```

## multi-line

starts with `#-` and terminated by `-#`

```
#- module.sc
Description of module.
Example:

module_init();
-#

func add(x, y) {
  #- adds 2 numbers and returns the result -#

  return x + y;
}
```

# Built-in calls
## `print(...)`

Print values to terminal  

```
let msg = "Important message";
print(msg);
```

## `println(...)`

Print values to terminal with newline  

```
let msg = "Critical message";
println(msg);
```

## `exec(command)`

Execute commands  

```
println("Right now is...");
exec("time");
exec("date");
```

## `as_str(value)`

Returns: `str`  

```
let score = 1337;

println("My score: " + as_str(score));
```

## `as_int(value)`

Returns: `int`  

```
let score = 1337;
let input_score = "-1000";

score = score + as_int(input_score);
println(score);
```

## `as_float(value)`

Returns: `float`  

```
let asdf = "1.25";

println(as_float(asdf));
```

## `file_open(path, mode)`

Opens a file from path with the specified mode  
Returns: `file`  

```
let file = file_open("readme.txt", "r");

if (file)
  println("File exist.");
```

## `file_read(file)`

*Optionally specify the length after* `file` *argument, otherwise read rest*

reads data from file by the specified length  
Returns: `str`  

```
let file = file_open("readme.txt", "r");

let content = file_read(file, 32);
println(content);
```
  
```
let file = file_open("readme.txt", "r");

let content = file_read(file);
println(content);
```

## `file_write(file, string)`

writes string into the specified file  

```
let file = file_open("readme.txt", "w");
file_write(file, "This is the start of the readme");
```

## `file_isfile(path)`

Checks if resolved path is a file  
Returns: `bool`

## `file_isfolder(path)`

Checks if resolved path is a folder  
Returns: `bool`

## `file_list()`

Lists item of current directory, or optionally from a specified path  
Returns: `list`, `null` if is not a folder or invalid path

## `input(prompt)`

Takes user input from terminal  
Returns: `str`  

```
let msg = input("Type your message: ");
println("Your message = ", msg);
```

## `config_has(path, name)`

Checks if a key name exists  
Returns: `bool`  

## `config_get(path, name)`

Retrieves key value from key name  
Returns: `str`  

## `list_init()`

Initialize an empty list  
Returns: `list`

## `list_push(list, value)`

Pushes a value into an existing list  
value is **any** type

## `list_get(list, index)`

Gets value from a specific index of an existing list  
Returns: `any`  

## `list_pop(list)`

Pops value from the left of an existing list  
Returns: `any`  

## `list_remove(list, index)`

Removes value from a specific index

## `list_clear(list)`

Clears every values in a list

## `list_str(list)`

Returns a string representation of the list.  
Returns: `str`

## `list_has(list, value)`

Checks if the list has `value`  
Returns: `bool`

## `sleep(ms)`

Sleeps in millisecond

## `sys_ticks()`

Gets current ticks.

## `argc()`

Returns the count of arguments.  
Returns: `int`

## `argv(index)`

Gets an argument from an index.  
Returns: `str`

## `rand()`

Generates random numbers.  
Returns: `int`

## `randrange(min, max)`

Generates random numbers within a range.  
Returns: `int`

## `color(name)`

Gets color by name, -1 if invalid  
Returns: `int`

## `color_rgb(r, g, b)`

Gets RGB value  
Returns: `int`

## `color_setfg(color)`

Sets print foreground color  
color names are in lowercase

## `color_setbg(color)`

Sets print background color  
color names are in lowercase

## `sys_log(msg)`

Writes to serial com1 and the terminal

## `exit(code)`

Aborts the execution returning the specified exit code for the shell

## `ata_slot()`

Get current active ata drive slot.

## `ata_serial()`

Get current drive serial number.

## `ata_rev()`

Get current drive firmware revision.

## `ata_model()`

Get current drive model number.

## `cpu_name()`

Get CPU name.

## `cpu_vendor()`

Get CPU vendor.

## `cpu_family()`

Get CPU family number.

## `cpu_model()`

Get CPU model number.

## `screen_init()`

Initializes script screen buffer.

## `screen_width()`

Get screen width  
Returns: `int`

## `screen_height()`

Get screen height  
Returns: `int`

## `screen_pitch()`

Get screen pitch  
Returns: `int`

## `screen_scale()`

Get screen scale  
Returns: `float`

## `screen_clear(color)`

Clears buffer with specified color

## `screen_draw(x, y, color)`

Draws pixel to buffer

## `screen_flush()`

Flushes backbuffer

## `printcap_init()`

Initialize print buffer. This buffer is used within the script runtime environment to capture print messages.  

## `printcap_get()`

Returns print buffer.  
Returns: `str`

## `printcap_close()`

Reset print buffer.

## `printcap_print(state)`
state: `bool`  

Sets print state. If **false**, disable print output (affetcs **print()**, and **println()**)

## `internal_getvars(type)`
type: `str` or `null`  

Gets defined variables up to where this function called.  
Returns: `varlist`  

```
func cmd_hello() {
  println("Hello!");
}

# get only function type
# passing null will not account variable's value type, as in get all defined variables so far
let vars = internal_getvars("function");

for (let i = 0; i < sizeof(vars); i += 1) {
  let name = internal_getname(vars[i]);

  if (string_startswith(name, "cmd_")) {
    let fn = internal_getvalue(vars[i]);

    fn();
  }
}

#- Outputs:
Hello!

-#
```

## `internal_getname(var)`
var: `var`

Gets the name of a variable.  
Returns: `str`

## `internal_getvalue(var)`
var: `var`

Gets the value of a variable.  
Returns: any