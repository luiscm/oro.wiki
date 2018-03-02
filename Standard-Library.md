# **String[](#string)**

**String.count(String) -> Integer**<br>
Returns the number of UTF-8 codepoints in the string.

```swift
String.count("address") # 7
```

**String.first(String) -> String**<br>
Returns the first character of the string.

```swift
String.first("profession") # p
```

**String.last(String) -> String**<br>
Returns the last character of the string.

```swift
String.last("user") /* r */
```

**String.lower(String) -> String**<br>
Converts all the characters of the string to lowercase.

```swift
String.lower("Age") # age
```

**String.upper(String) -> String**<br>
Converts all the characters of the string to uppercase.

```swift
String.upper("date") # DATE
```

**String.capitalize(String) -> String**<br>
Capitalize the string to title case. All the first characters of words will be uppercase.<br>

```swift
String.capitalize("luis costa") // "Luis Costa"
```

**String.reverse(String) -> String**<br>
Reverses the characters of the string.

```swift
String.reverse("roma") // amor
String.reverse("Oro Language") // "egaugnaL orO"
```

**String.slice(String, start Integer, length Integer) -> String**<br>
Returns a substring from `start` with `length`.

```swift
String.slice("hello", 2, 3) # llo
```

**String.trim(String, subset String) -> String**<br>
Removes all the characters from `subset` from the start and end of the string.

```swift
"[" + String.trim("  hello world  ", " ") + "]" // [ hello world ]
String.trim("!@LuisCM@!", "!@") // "LuisCM"
```

**String.trimLeft(String, subset String) -> String**<br>
Removes all the characters from `subset` from the start of the string.

```swift
String.trimLeft("  hello world  hello world", " ") // [ hello world  hello world]
```

**String.trimRight(String, subset String) -> String**<br>
Removes all the characters from `subset` from the end of the string.

```swift
String.trimRight("  hello world  ", " ") // [  hello world ]
```

**String.join(Array, sep String) -> String**<br>
Joins an array with `sep` into a string.

```swift
String.join(["luis", "moreira"], " carlos ") // "luis carlos moreira"
```

**String.split(String, sep String) -> Array**<br>
Splits a string by `sep` into an array.

```swift
String.split("hello world", " ") // ["hello", "world"]
```

**String.starts?(String, prefix String) -> Boolean**<br>
Checks if the string starts with `prefix`.

```swift
String.starts?("abc", "a") # true
```

**String.ends?(String, suffix String) -> Boolean**<br>
Checks if the string ends with `suffix`.

```swift
String.ends?("abc", "c") # true
```

**String.contains?(String, search String) -> Boolean**<br>
Checks if the string contains `search`.

```swift
String.contains?("hello", "ll") // true
String.contains?("a2b3c5", "b") // true
```

**String.replace(String, search String, replace String) -> String**<br>
Replaces `replace` with `search` in the string.

```swift
String.replace("hello", "ll", "LL") // "heLLo"
```

**String.match?(String, regex String) -> Boolean**<br>
Checks if the string matches a PCRE-compatible regular expression.

```swift
String.match?("123", "[a-z]+") // true
```

***

# **Math[](#math)**

**Math.pi -> Float**<br>
Returns the constant pi.

```swift
Math.pi # 3.141593
```

**Math.e -> Float**<br>
Returns the constant e.

```swift
Math.e # 2.718282
```

**Math.floor(Float) -> Integer**<br>
Rounds the number to the closest low integer.

```swift
Math.floor(12.7) // 12
```

**Math.ceil(Float) -> Integer**<br>
Rounds the number to the closest high integer.

```swift
Math.ceil(24.5) // 25
```

**Math.max(Float|Integer, Float|Integer) -> Float|Integer**<br>
Returns the biggest of the two numbers.

```swift
Math.max(33, 22) # 33
```

**Math.min(Float|Integer, Float|Integer) -> Float|Integer**<br>
Returns the smallest of the two numbers.

```swift
Math.min(104, 73) # 73
```

**Math.random(min Integer, max Integer) -> Integer**<br>
Generates a pseudo random number between `min` and `max`.<br>
Not a cryptographically pseudo random number.

```swift
Math.random(50, 200) // 197
```

**Math.abs(Float|Integer) -> Float|Integer**<br>
Returns the absolute value of the number.

```swift
Math.abs(-69) # 69
```

**Math.pow(Float|Integer, exponent Float|Integer) -> Float|Integer**<br>
Returns the exponentiation of the number with exponent.

```swift
Math.pow(256, 2) # 65536
```

***

# **Enum[](#enum)**

**Enum.size(Array) -> Integer**<br>
Returns the number of elements in the enumerable.

```swift
Enum.size(1..10) # 10
```

**Enum.empty?(Array) -> Boolean**<br>
Checks if the enumerable is empty.

```swift
Enum.empty?(1..10) # false
Enum.empty?([]) # true
```

**Enum.reverse(Array) -> Array**<br>
Reverses the elements of the enumerable.

```swift
Enum.reverse([1, 2, 3]) // [3, 2, 1]
Enum.reverse(1..10) // [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
```

**Enum.first(Array) -> Any**<br>
Returns the first element of the array.

```swift
Enum.first(1..5) # 1
Enum.first(["abc", "q", "wrere"]) # abc
```

**Enum.last(Array) -> Any**<br>
Returns the last element of the array.

```swift
Enum.last(1..10) # 10
Enum.last(["a", "b", "c"]) # c
```

**Enum.insert(Array, element Any) -> Array**<br>
Insert `element` at the end of the array.

```swift
Enum.insert([1, 2], 3) // [1, 2, 3]
Enum.insert(1..5, 6) // [1, 2, 3, 4, 5, 6]
```

**Enum.delete(Array, index) -> Array**<br>
Delete an element at `index`.

```swift
Enum.delete(1..5, 3) # [1, 2, 3, 5]
```

**Enum.map(Array, fun Function(element)) -> Array**<br>
Maps function `fun` to every element of the array.<br>
The `element` parameter represents the array element in iteration.

```swift
Enum.map([1, 2, 3], (x) -> x * x) // [1, 4, 9]
Enum.map(1..10, (x) -> x * 2) // [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
```

**Enum.filter(Array, fun Function(element)) -> Array**<br>
Keeps every element of the array for which the function `fun` returns true,<br>
`element` is the array element in iteration.

```swift
Enum.filter(1..10, (x) -> x % 2 == 1) // [1, 3, 5, 7, 9]
```

**Enum.reduce(Array, start Any, fun Function(element, accumulator)) -> Any**<br>
Maps function `fun` to every element of the array, accumulating the `start` value,<br>
`element` is the array element in iteration and `accumulator` the accumulated value.

```swift
Enum.reduce([1, 2, 3], 0, (x, acc) -> x + acc) // 6

val calc = fn mult, ...nums
  mult * Enum.reduce(nums, 0, fn x, acc do x + acc end)
end
print("reduce ")
println(calc(10, 1, 2, 3, 4)) # 100

val calc2 = fn mult, ...nums
  mult * Enum.reduce(nums, 0, (x, acc) -> x + acc)
end

print("reduce ")
println(calc2(10, 1, 2, 3, 4)) // 100
```

**Enum.find(Array, fun Function(element)) -> Any**<br>
Returns the first element for which the function `fun` returns true.<br>
This is a shortcut to running: Enum.first(Enum.filter(...)) `element` is the array element in iteration.

```swift
Enum.find("a".."z", (x) -> x == "b") // b
Enum.find(1..10, (x) -> x % 2 == 0) // 2
```

**Enum.contains?(Array, search Any) -> Boolean**<br>
Checks if the enumerable contains an element `search`.

```swift
Enum.contains?(["hello", "world"], "hello") // true
Enum.contains?(1..10, 6) // true
```

**Enum.unique(Array) -> Array**<br>
Removes all duplicate values from the array.

```swift
Enum.unique([0, 1, 1, 2, 3]) // [0, 1, 2, 3]
Enum.unique([10, 1, 9, 2, 3, 4, 5, 6, 4, 2, 9, 10]) // [10, 1, 9, 2, 3, 4, 5, 6]
```

**Enum.random(Array) -> Any**<br>
Returns a random element from the array.<br>
The function that calculates the random index is not cryptographically secure, if that matters.

```swift
Enum.random(1..100)
Enum.random(100..1)
```

***

# **Dictionary[](#dictionary)**

**Dictionary.size(Dictionary) -> Integer**<br>
Returns the number of elements in a dictionary.

```swift
val user = ["name" => "Luis", "profession" => "Developer", "age" => 50]
Dictionary.size(user) # 3
```

**Dictionary.contains?(Dictionary, key String) -> Boolean**<br>
Checks if the dictionary contains a `key`.

```swift
Dictionary.contains?(user, "age") # true
```

**Dictionary.empty?(Dictionary) -> Boolean**<br>
Checks if the dictionary is empty.

```swift
Dictionary.empty?(user)
```

**Dictionary.insert(Dictionary, key String, value Any) -> Dictionary**<br>
Inserts a `key` with `value` into the dictionary.

```swift
Dictionary.insert(["name" => "Carlos", "age" => 50], "single", false) # age => 50, single => false, name => Carlos]
Dictionary.insert(user, "address", "St One, 100") # [profession => Developer, age => 50, address => St One, 100, name => Luis]
```

**Dictionary.update(Dictionary, key String, value Any) -> Dictionary**<br>
Update a `key` with `value` on the dictionary.

```swift
Dictionary.update(["name" => "Carlos", "age" => 50], "name", "Alberto") # [name => Alberto, age => 50]
Dictionary.update(user, "address", "St Two, 60") # [profession => Developer, age => 50, address => St Two, 60, name => Luis]
```

**Dictionary.delete(Dictionary, key) -> Dictionary**<br>
Deletes the `key` from the dictionary.

```swift
Dictionary.delete(["name" => "Carlos", "age" => 50], "age") # [name => Carlos]
Dictionary.delete(user, "address") # [age => 50, name => Luis, profession => Developer]
```

***

# **Type[](#type)**

**Type.of(Any) -> String**<br>
Returns the type as String of the value.

```swift
Type.of(2001) // Integer
```

**Type.isNumber?(Any) -> Boolean**<br>
Checks if the type is an Integer or Float.

```swift
Type.isNumber?(12) // true
```

**Type.toString(Any) -> String**<br>
Tries to convert the value to String.

```swift
Type.toString(57) // 57
```

**Type.toInteger(Any) -> Integer**<br>
Tries to convert the value to integer.

```swift
Type.toInteger(74) // 74 
```

**Type.toFloat(Any) -> Float**<br>
Tries to convert the value to Float.

```swift
Type.toFloat(90.67) // 90.670000
```

Type.toArray(Any) -> Array
Tries to convert the value to a single element array.

```swift
Type.toArray(80.12) // [80.120000]
```

***
