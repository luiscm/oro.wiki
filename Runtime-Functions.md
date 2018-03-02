# **Runtime Functions[](#runtimefunctions)**

**echo(Any) --> Any**<br>
Print any element´s in new line.

```swift
echo("Oro Language") # Oro Language
```

**put(Any) -> Any**<br>
Print any element´s in line.

```swift
put("Hello Oro Language") # Hello Oro Language
```

**puts(Any) -> Any**<br>
Print any element´s in new line.

```swift
puts("Hello World") # Hello World
```

**write(Any) -> Any**<br>
Print any element´s in line.

```swift
write("Hello World") # Hello World
```

**writeln(Any) -> Any**<br>
Print any element´s in new line.

```swift
writeln("Hello World") # Hello World
```

**print(Any) -> Any**<br>
Print any element´s in line.

```swift
print("Hello World") # Hello World
```

**println(Any) -> Any**<br>
Print any element´s in new line.

```swift
println("Hello World") # Hello World
```

**prompt(Any) -> Any**<br>
Read input from console line.

```swift
prompt("Enter the password: ")
```

**quit()**<br>
Exit to REPL.

```swift
quit()
```

**typeof(Any) -> Any**<br>
Return of type Any.

```swift
typeof(1) # Integer
```

**len(Any) -> Integer**<br>
Return count of Any.

```swift
len("abcde") # 5 
```

**first(Any) -> Any**<br>
Return the one element of the array.

```swift
first([123,4,5,6,7]) # 123
```

**last(Any) -> Any**<br>
Return the last element of the array.

```swift
last([123,4,5,6,7]) # 7
```

**rest(Any) -> Any**<br>
Returns the second element in front of the array.

```swift
rest([123,4,5,6,7]) # [4, 5, 6, 7]
```

**push(Any) -> Any**<br>
Adds the element to the end of the array.

```swift
push([123,4,5,6,7], 99) # [123, 4, 5, 6, 7, 99]
```

**push(Any) -> Any**<br>
Adds the element to the end of the array.

```swift
push([123,4,5,6,7], 99) # [123, 4, 5, 6, 7, 99]
```

**String(Any), Integer(Any), Float(Any) and Array(Any)**<br>
Returns any type.

```swift
String(1) # 1
Integer(12.2) # 12
Float("12.29") # 12.290000
Array("1, 2, 3") # [1, 2, 3]
```

**Functions Environment(), NameVersionEnvironment(), Name(), Version(), NameVersion(), AuthorName(), AuthorEmail() and Copyright()**<br>
Return string´s of the environment of the Oro Language.

```swift
Name() # Oro Programming Language
AuthorName() # LuisCM
```

**Functions used in the standard library and runtime internally.**<br>

```swift
panic(), runtime_rand(), runtime_tolower(), runtime_toupper(), runtime_regex_match()
```

***
