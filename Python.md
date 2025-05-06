https://www.analyticsvidhya.com/articles/python-coding-interview-questions/

# Method Chaining: 
technique where multiple methods are called on an object in a single statement. Each method returns an object, allowing the next method to be called on it.
result = s.replace(" ", "").lower()

In Python, you can chain as many methods as you need, as long as each method returns an object that supports the next method in the chain.
result = s.replace(" ", "").lower().strip().capitalize()
* replace(" ", "") removes all spaces.
* lower() converts the string to lowercase.
* strip() removes any leading or trailing whitespace (though there isn't any in this case).
* capitalize() capitalizes the first character of the string.

# range()
excludes the last number
* range(stop): Generates numbers from 0 to stop - 1.
* range(start, stop): Generates numbers from start to stop - 1.
* range(start, stop, step): Generates numbers from start to stop - 1, incrementing by step.


# lists
Remember: Lists start iteration at 0.

Here are some common list methods:

append(x): Adds an element x to the end of the list.
insert(i, x): Inserts an element x at index i.
remove(x): Removes the first occurrence of element x.
pop(i): Removes and returns the element at index i.
sort(): Sorts the list in ascending order.
reverse(): Reverses the order of the list.
index(x): Returns the index of the first occurrence of element x.
count(x): Returns the number of occurrences of element x.
len(my_list): This function returns the number of elements in my_list.

`original_list = [1, 2, 3, 4, 5]`

`new_list = original_list.copy()`

`print("Original list:", original_list)`

`print("New list:", new_list)`


`alphabet = [False] * 26`
`[False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False, False]`


Lists are ordered collections. The order in which you add elements is preserved. You can access elements in a list by their index.

Sets are unordered collections. You cannot access elements in a set using an index.




# try except

`try:`
    `# Attempt to convert the string to an integer`
    `integer_number = int(string_number)`
    `print("The integer number is:", integer_number)`
`except ValueError:`
    `print("The string is not a valid integer.")`


# Convert the string to an integer
integer_number = int(string_number)


linked list


# eval()
convert input into to a list.


### Type Conversion and Type Casting
Type conversion is done by the python itself. 
Type casting is manually changing the type.