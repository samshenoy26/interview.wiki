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