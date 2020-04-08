Yatta provides following functions and modules as part of the standard library.

# Functions
* `println <value>` - Prints a value to the standard output
* `sleep <milis>` - Suspends computation by `<milis>` miliseconds
* `async <0-arg lambda>` - Executes the lambda asynchronously
* `identity <value>` - Returns the value provided to it as an argument, without any modification
* `to_string <value>` - Converts any value to its string representation
* `system <seq of args>` - Executes a system command, arguments can be passed as additional elements of the sequence
* `eval <string>` - Dynamically evaluates the string as a Yatta expression

# Modules
* Types - contains functions for checking a type of a value
* Seq - contains functions for manipulating sequences
* Set - contains functions for manipulating sets
* Dict - contains functions for manipulating dictionaries
* File - contains functions for manipulating files
* Transducers - contains reducer transformers, used for example by generators
* Time - contains functions for reading current time
* JSON - JSON parser and generator functions
* STM - Software Transactional Memory
* Tuple - helper functions for analyzing/manipulating tuples
* [[http\Client]] - simple HTTP client
