
* let and var
* Types
	* Fundamental types (types we can get without any imports)
		* Bool
		* Int
		* Double
		* Optional (an enum type that holds nothing or holds one item)
	* Collections
		* Ordered collection
			* Array (ordered sequence)
			* Character (a sequence of Unicode code points representing a grapheme)
			* String (an ordered sequence of Characters)
		* Unordered
			* Dictionary (key-value pairs)
	* User-defined types
		* `struct` (value semantics)
		* `class` (reference semantics)
		* `protocol` (specifies behavior that other types may adopt)
		* `enum` (declares an enumerated type)
			* Explicit enumeration of possible cases
			* A case may have associated data
			* If there is no associated data, may specify underlying rawValue


* Control flow
	* if, else, else if
	* switch..case
	* for loops
	* while
	* conditional binding (aka if let, while let)
	* Functions
		* Declaring and implementing a function
		* Parts of every function
			* Name of the function
			* Parameters
				* Named parameters
					* Internal parameter alias
				* Unnamed parameters (parameter with underscore as external name)
			* Return type
			* Body of the function
		* Calling a function

* Organizing code into modules and executables
	* Compiling and running code
		* Providing and reading command line arguments
		* Running code directly with `swift mycode.swift`
		* Compiling directly with `swiftc mycode.swift` and then `./mycode`
		* Organizing code into a swift package
			* `Package.swift` declares dependencies and targets
			* By default, each subdir in `Sources` is a module
			* By default, test code goes in `Tests`
			* Building using `swift build`
			* Running using `swift run`
			* Testing using `swift test`


## Sample exam question 1

Explain why the first code is OK but the second is not

```swift
var foo = 17
foo += 3
print(foo)
```

```swift
let foo = 17
foo += 3
print(foo)
```

## Sample exam question 2

Does the following code compile? If not, explain why and change the code so that it does compile.

```swift
let foo = 17
foo += 3
print(foo)
```

