### Integers
Ints are signed 32-bit integers.

```kaiper
1
```

### Numbers
Numbers are signed 64-bit double precision.

```kaiper
1.234
```

### Nulls
Kaiper has the `null` value.

```kaiper
null
```

### Booleans
Boolean values `true` and `false` are present in Kaiper.

```kaiper
true
false
```

### Strings
Kaiper supports strings encoded in UTF-8, which are created by writing text between single or double quotes.

Double quoted strings support interpolation, while single quoted strings do not.
```kaiper
"Hello, the value of PI is ${Math.PI}"
'I'm also a valid string, but I can't do interpolation!'
```

### Arrays
Arrays are denoted by enclosing square brackets in Kaiper. The contents can be of any type.
```kaiper
[1, 2.5, 3, true, "hello", "world"]

# Get index
array[0]

# Set index
array[0] = "Hello"
```

### Dictionaries
Dictionaries are Kaiper's maps. The keys and values can be of any type.
```kaiper
["key": "value", 1: 2]

# Get values
map["key"]
map[1]

# Set values
map["key"] = "value"
map[1] = 2
```

### Tuples
Tuples are like arrays; they can hold any values. They are created by simply joining 2 elements with a comma `,`.
```kaiper
1, 2, 3, true
```

Tuple values can be named. However, you can not mix positional and named tuple pairs.
```kaiper
// Valid
1, 2, 3, a: 4, b: 5
x: 1, y: 2, z: 3

// Invalid
x: 1, 2
```

### Anonymous Functions
Functions are first class constructs in Kaiper. More information on the [Functions wiki page](../Functions).

```kaiper
def(args...) { expr }
def(args...) = expr
def { args... -> expr }
def _ + 0
```