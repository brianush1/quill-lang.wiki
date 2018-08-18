# System::Math
*A class containing helpful math operations*

The mathematical constant π

**const** PI = 3.14159265358979323846

***

The mathematical constant *e*

**const** E = 2.7182818284590452354

***

Rounds the given value towards negative infinity

**const function** Floor(value)

***

Rounds the given value towards positive infinity

**const function** Ceil(value)

***

Returns *x* raised to the power of *y*

**const function** Pow(x, y)

***

Returns the logarithm base *e* of the given value

**const function** LogE(value)

***

Returns the logarithm base 10 of the given value

**const function** Log10(value)

***

Returns the logarithm base 2 of the given value

**const function** Log2(value)

# System::Output
*Standard output*

Writes a string to the output

**const function** Write(value)

***

Writes a string to the output, followed by a newline

**const function** WriteLine(value)

***

Writes a formatted string to the output

**const function** WriteF(value, ...args)

***

Writes multiple strings to the output, separated by a space and followed by a newline

**const function** Log(...values)

# System::Process
*A class representing a process*

Start a new process

**new** Process(file, args)

# String
*A class representing a piece of text*

Turn a non-string object into its string representation

**const function** ToString(object)

***

Turn a string into its numeric representation

**function** ToNumber()

***

Replace all occurrences of a string with another

**function** Replace(string, replacement)

***

Returns a substring of the original string

**function** Substring(start, finish)

***

Repeats the string a number of times

**function** Repeat(times)

***

Turns all the characters in the string to uppercase

**function** ToUppercase()

***

Turns all the characters in the string to lowercase

**function** ToLowercase()

***

Returns the character represented by the given ASCII value

**const function** Char(value)

***

Reverses the string

**function** Reverse()

***

Returns the ASCII value of the first character in the string

**function** Byte()

***

Returns a boolean indicating whether this string contains a substring or not

**function** Contains(substring)

***

Concatenates two strings together

stringA **+** stringB

# System::Table
*A class containing helpful table utilities*

Returns a boolean indicating whether or not a table contains a value

**const function** Contains(table, value)

***

Adds a value to the end of an array table

**const function** Insert(array, value)

# System.IO::File
*A class representing a file*

Opens a file

**const function** Open(path, mode)

***

Checks if a file exists (currently not implemented)

**const function** Exists(path)

***

Closes the file

**function** Dispose()

***

Reads all of the contents of a file

**function** ReadAll()

***

Reads a line of the file

**function** ReadLine()

***

Reads one character from the file

**function** ReadChar()

***

Returns true if the file has been read to the end

**function** EOF()

***

Writes a string to the file

**function** Write(string)

***

Writes a string to the file, following by a newline

**function** WriteLine(string)

***

Updates the file

**function** Flush()

# System.IO::Directory
*A class representing a directory*

The path separator used on the current system

**const** PathSeparator