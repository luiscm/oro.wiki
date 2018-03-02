### **[String](#String)**

***

**String.count(String) -> Integer**<br>
Returns the number of UTF-8 codepoints in the string.

`String.count("address") # 7`

**String.first(String) -> String**<br>
Returns the first character of the string.

`String.first("profession") # p`

**String.last(String) -> String**<br>
Returns the last character of the string.

`String.last("user") /* r */`

**String.lower(String) -> String**<br>
Converts all the characters of the string to lowercase.

`String.lower("Age") # age`

**String.upper(String) -> String**<br>
Converts all the characters of the string to uppercase.

`String.upper("date") # DATE`

**String.capitalize(String) -> String**<br>
Capitalize the string to title case. All the first characters of words will be uppercase.<br>

`String.capitalize("luis costa") // "Luis Costa"`

**String.reverse(String) -> String**<br>
Reverses the characters of the string.

`String.reverse("roma") // amor`<br>
`String.reverse("Oro Language") // "egaugnaL orO"`

**String.slice(String, start Integer, length Integer) -> String**<br>
Returns a substring from `start` with `length` length.

`String.slice("hello", 2, 3) # llo`

**String.trim(String, subset String) -> String**<br>
Removes all the characters from `subset` from the start and end of the string.

`"[" + String.trim("  hello world  ", " ") + "]" // [ hello world ]`<br>
`String.trim("!@LuisCM@!", "!@") // "LuisCM"`

**String.trimLeft(String, subset String) -> String**<br>
Removes all the characters from `subset` from the start of the string.

`String.trimLeft("  hello world  hello world", " ") // [ hello world  hello world]`

**String.trimRight(String, subset String) -> String**<br>
Removes all the characters from `subset` from the end of the string.

`String.trimRight("  hello world  ", " ") // [  hello world ]`

**String.join(Array, sep String) -> String**<br>
Joins an array with `sep` into a string.

`String.join(["luis", "moreira"], " carlos ") // "luis carlos moreira"`

**String.split(String, sep String) -> Array**<br>
Splits a string by `sep` into an array.

`String.split("hello world", " ") // ["hello", "world"]`

**String.starts?(String, prefix String) -> Boolean**<br>
Checks if the string starts with `prefix`.

`String.starts?("abc", "a") # true`

**String.ends?(String, suffix String) -> Boolean**<br>
Checks if the string ends with `suffix`.

`String.ends?("abc", "c") # true`

**String.contains?(String, search String) -> Boolean**<br>
Checks if the string contains `search`.

`String.contains?("hello", "ll") // true`<br>
`String.contains?("a2b3c5", "b") // true`

**String.replace(String, search String, replace String) -> String**<br>
Replaces `replace` with `search` in the string.

`String.replace("hello", "ll", "LL") // "heLLo"`

**String.match?(String, regex String) -> Boolean**<br>
Checks if the string matches a PCRE-compatible regular expression.

`String.match?("123", "[a-z]+") // true`


### **[Math](#Math)**

***

**Math.pi -> Float**<br>
Returns the constant pi.

**Math.e -> Float**<br>
Returns the constant e.

**Math.floor(Float) -> Int**<br>
Rounds the number to the closest low integer.

`Math.floor(12.7) // 12`

**Math.ceil(Float) -> Int**<br>
Rounds the number to the closest high integer.

`Math.ceil(24.5) // 25`

**Math.max(Float|Int, Float|Int) -> Float|Int**<br>
Returns the biggest of the two numbers.

`Math.max(33, 22) # 33`

**Math.min(Float|Int, Float|Int) -> Float|Int**<br>
Returns the smallest of the two numbers.

`Math.min(104, 73) # 73`

**Math.random(min Int, max Int) -> Int**<br>
Generates a pseudorandom number between `min` and `max`.
Not a cryptographically pseudorandom number.

`Math.random(50, 200) // 197`

**Math.abs(Float|Int) -> Float|Int**<br>
Returns the absolute value of the number.

`Math.abs(-69) # 69`

**Math.pow(Float|Int, exponent Float|Int) -> Float|Int**<br>
Returns the exponentiation of the number with exponent.

`Math.pow(256, 2) # 65536`


### **[Enum](#Enum)**

***

**Enum.size(Array) -> Integer**<br>
Returns the number of elements in the enumerable.

`Enum.size(1..10) # 10`

**Enum.empty?(Array) -> Boolean**<br>
Checks if the enumerable is empty.

`Enum.empty?(1..10) # false`
`Enum.empty?([]) # true`

**Enum.reverse(Array) -> Array**<br>
Reverses the elements of the enumerable.

`Enum.reverse([1, 2, 3]) // [3, 2, 1]`
`Enum.reverse(1..10) # [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]`

**Enum.first(Array)**<br>
Returns the first element of the array.

`Enum.first(1..5) # 1`
`num.first(["abc", "q", "wrere"]) # abc`

**Enum.last(Array)**<br>
Returns the last element of the array.

`Enum.last(1..10) # 10`
`Enum.last(["a", "b", "c"]) # c`

**Enum.insert(Array, element) -> Array**<br>
Insert `element` at the end of the array.

`Enum.insert([1, 2], 3) // [1, 2, 3]`
`Enum.insert(1..5, 6) // [1, 2, 3, 4, 5, 6]`

**Enum.delete(Array, index) -> Array**<br>
Delete an element at `index` index.

`Enum.delete(1..5, 3) # [1, 2, 3, 5]`

**Enum.map(Array, fun Function(element)) -> Array**<br>
Maps function `fun` to every element of the array.<br>
The `element` parameter represents the array element in iteration.

`Enum.map([1, 2, 3], (x) -> x * x) // [1, 4, 9]`
`Enum.map(1..10, (x) -> x * 2) // [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]`

**Enum.filter(Array, fun Function(element)) -> Array**<br>
Keeps every element of the array for which the function `fun` returns true,<br>
`element` is the array element in iteration.

`Enum.filter(1..10, (x) -> x % 2 == 1) // [1, 3, 5, 7, 9]`

**Enum.reduce(Array, start, fun Function(element, accumulator))**<br>
Maps function `fun` to every element of the array, accumulating the `start` value,<br>
`element` is the array element in iteration and `accumulator` the accumulated value.

`Enum.reduce([1, 2, 3], 0, (x, acc) -> x + acc) // 6`<br><br>
`val calc = fn mult, ...nums
  mult * Enum.reduce(nums, 0, fn x, acc do x + acc end)
end
print("reduce ")
println(calc(10, 1, 2, 3, 4)) # 100`
`val calc2 = fn mult, ...nums
  mult * Enum.reduce(nums, 0, (x, acc) -> x + acc)
end
print("reduce ")
println(calc2(10, 1, 2, 3, 4)) // 100`

**Enum.find(Array, fun Function(element))**<br>
Returns the first element for which the function `fun` returns true.<br>
This is a shortcut to running: Enum.first(Enum.filter(...))<br>
`element` is the array element in iteration.

`Enum.find("a".."z", (x) -> x == "b") // b`
`Enum.find(1..10, (x) -> x % 2 == 0) // 2`

**Enum.contains?(Array, search) -> Boolean**<br>
Checks if the enumerable contains an element `search`.

`Enum.contains?(["hello", "world"], "hello") // true`
`Enum.contains?(1..10, 6) // true`

**Enum.unique(Array) -> Array**<br>
Removes all duplicate values from the array.

`Enum.unique([0, 1, 1, 2, 3]) // [0, 1, 2, 3]`
`Enum.unique([10, 1, 9, 2, 3, 4, 5, 6, 4, 2, 9, 10])`

**Enum.random(Array)**<br>
Returns a random element from the array.<br>
The function that calculates the random index is not cryptographically secure, if that matters.

`Enum.random(1..100)`
`Enum.random(100..1)`




### **[Dictionary](#Dictionary)**

***

### **[Type](#Type)**

***
