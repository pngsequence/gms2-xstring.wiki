### [`xstring_compare(str1, str2)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_compare/xstring_compare.gml)
> Returns whether two strings are the same.

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| `str1` | String | The first string to compare. |
| `str2` | String | The second string to compare. |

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

### [`xstring_concat(...)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_concat/xstring_concat.gml)
> Concatenates multiple strings and/or characters together.

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| `...` | String/Real | Takes an arbitrary amount of parameters. |

Example:

```c#

var name = "Inigo Montoya";
var line = xstring_concat("My name is ", name, ".You killed my father. Prepare to die."); 

```

<br>


### [`xstring_contains(str, substr)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_contains/xstring_contains.gml)
> Returns true if a string contains another string.

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| `str` | String | The string to check against. |
| `substr` | String | The string to look for. |

Example:

```c#

var favorite_color = "crimson red";

if(xstring_contains(favorite_color, "red")) {
   background_color = c_red;
}

```

<br>

### [`xstring_count(str, substr)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_count/xstring_count.gml)
> Returns the amount of times a substring appears inside the given string.

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| `str` | String | The string to check against. |
| `substr` | String | The string to count for. |

Example:

```c#

var check = "apple banana apple apple banana apple";

var apples = xstring_count(check, "apple");
var bananas = xstring_count(check, "banana");

```

<br>

### [`xstring_enclose(str, ends)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_enclose/xstring_enclose.gml)
> Encloses a string in a set of characters.

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| `str` | String | The string to enclose. |
| `ends` | String | The symbols to append to the start and end of the string. Is split in half and appended to the front and back. |

Example:

```c#

var html_element = "div";
var tag = xstring_enclose(html_element, "<>");

```

<br>

### [`xstring_ends_with(str, substr)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_ends_with/xstring_ends_with.gml)
> Returns whether a string ends with the specified substring.

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| `str` | String | The string to check against. |
| `substr` | String | The substring to check for. |

Example:

```c#

var sentence = "The weather is great today.";

if(xstring_ends_with(sentence, ".")) {
   show_message("That was a full, proper sentence!");
}

```

<br>

### [`xstring_from_ascii(code)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_from_ascii/xstring_from_ascii.gml)
> Converts an ascii code to a character.

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| `code` | Real | The character code to convert. |

Example:

```c#

var ascii_char = xstring_from_ascii(65); //A

```

<br>

### [`xstring_index_of(str, substr)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_index_of/xstring_index_of.gml)
> Finds the index of a substring inside a string. Wrapper function of GMS2 implementation.

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| `str` | String | The string to search. |
| `substr` | String | The substring to search for. |

Example:

```c#

var sentence = "I love television!";
var tv_index = xstring_index_of(sentence, "television"); //8

```

<br>

### [`xstring_last_index_of(str, substr)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_last_index_of/xstring_last_index_of.gml)
> Finds the last index of a substring inside a string.

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| `str` | String | The string to search. |
| `substr` | String | The substring to search for. |

Example:

```c#

var str = "How much wood could a woodchuck chuck if a woodchuck could chuck wood?";
var substr = "chuck";

var last_chuck = xstring_last_index_of(str, substr);

```

<br>

### [`xstring_pad_end(str, substr, count)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_pad_end/xstring_pad_end.gml)
> Appends the end of a string with a substring.

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| `str` | String | The string to search. |
| `substr` | String | The substring to pad the end with. |
| `count` | Real | How many times the padding is repeated. Default is 1. |

Example:

```c#

var username = "xXdragonLover";
var emo_username = xstring_pad_end(username, "Xx");

```

<br>

### [`xstring_pad_start(str, substr, count)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_pad_start/xstring_pad_start.gml)
> Appends the start of a string with a substring.

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| `str` | String | The string to search. |
| `substr` | String | The substring to pad the start with. |
| `count` | Real | How many times the padding is repeated. Default is 1. |

Example:

```c#

var username = "horseLoverXx";
var emo_username = xstring_pad_start(username, "xX");

```

<br>

### [`xstring_slice(str, front, back)`](https://github.com/pngsequence/gms2-xstring/blob/main/scripts/xstring_split/xstring_split.gml)
> Extracts a part of a string and returns the extracted part in a new string.

| Parameter  | Type | Description |
| ------------- | ------------- | ------------- |
| `str` | String | The string to extract from. |
| `front` | Real | The start position to extract. |
| `back` | Real | The end position to extract (not included). |

Example:

```c#

var text = "Hello world!";
var hello = xstring_slice(text, 0, 5);

```

<br>