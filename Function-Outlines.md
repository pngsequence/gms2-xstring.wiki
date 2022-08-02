### [`xstring_compare(str1, str2)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_compare/xstring_compare.gml)
> Returns whether two strings are the same.

| Parameter  | Description |
| ------------- | ------------- |
| `str1` | The first string to compare. |
| `str2` | The second string to compare. |

Example:

```c#

var ex1 = "Apple";
var ex2 = "Orange";

//true
if(xstring_compare(ex1, ex1)) {
   show_message("Apples are apples.");
}

//false
if(xstring_compare(ex1, ex2)) {
   show_message("Apples are not organges.");
}

```

<br>

***

<br>

### [`xstring_concat(...)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_concat/xstring_concat.gml)
> Concatenates multiple strings and/or characters together.

| Parameter  | Description |
| ------------- | ------------- |
| `...` | Takes an arbitrary amount of parameters. |

Example:

```c#

var name = "Inigo Montoya";
var line = xstring_concat("My name is ", name, ".You killed my father. Prepare to die."); 

```

<br>

***

<br>

### [`xstring_contains(str, substr)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_contains/xstring_contains.gml)
> Returns true if a string contains another string.

| Parameter  | Description |
| ------------- | ------------- |
| `str` | The string to check against. |
| `substr` | The string to look for. |

Example:

```c#

var favorite_color = "crimson red";

if(xstring_contains(favorite_color, "red")) {
   background_color = c_red;
}

```

<br>

***

<br>

### [`xstring_count(str, substr)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_count/xstring_count.gml)
> Returns the amount of times a substring appears inside the given string.

| Parameter  | Description |
| ------------- | ------------- |
| `str` | The string to check against. |
| `substr` | The string to count for. |

Example:

```c#

var check = "apple banana apple apple banana apple";

var apples = xstring_count(check, "apple");
var bananas = xstring_count(check, "banana");

```

<br>

***

<br>
