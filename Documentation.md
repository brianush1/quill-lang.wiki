**NOTE:** This documentation is a work in progress. Conventions will not be discussed in the documentation. Please follow all conventions as outlined in the [Conventions](https://github.com/brianush1/quill-lang/wiki/Conventions) page of this wiki.

# Format of a Quill program
Quill is designed as a dynamic object-oriented language. In Quill, a single compilation unit is a project. Projects contain files and folders, which each should contain a namespace, some `using` statements, and a number of classes or enums in no specified order. However, they are allowed to contain multiple classes.

The namespace can be any valid identifier, as described in the [Tokens](https://github.com/brianush1/quill-lang/wiki/Documentation#tokens) section. The syntax for this is `namespace [Namespace]`. Note that, while namespaces can contain dots (`.`), they are simply part of the name. They are not indexes. Assuming there is a class in namespace `A.B` called `C` (`A.B::C`), and a `using A`, this would not be valid: `B::C`, while this would be valid: `A.B::C`. Although the `A` namespace was imported, `A.B` is not under `A`.

Any number of `using` statements may come after the namespace. The syntax for this is `using [Namespace]`. This makes it possible to omit the `Namespace::Object` prefix that must be used when accessing a class or enum.

The syntax for a class and the items it holds is as follows:

	class ClassName
		
		const Constant = Value
		
		new ClassName()
			-- the class constructor
		end
		
		function AnyFunction(parameter1, parameter2, ...parameters)
			-- parameters is an array table
			-- self refers to the instance of the class
			self.Variable = parameter1
		end
		
	end

And the syntax for an enum is as follows:

	enum Enum
		Item1,
		Item2 = 52,
		Item3 = 723,
		Item4
	end

# Syntax
Basically Lua
## Statements
### Return
A return statement consists of the `return` keyword, followed by an expression.
### Local
A local statement consists of the `local` keyword, followed by an identifier (the local variable name).
After the identifier, an optional `=` may follow. If this equal sign is present, the expression after it will be what the variable is initialized to when it's created.
### Break
A break statement consists only of the `break` keyword
### If
An if statement consists of the keyword `if`, followed by an expression, and then by a `then` keyword. After this, a block will be parsed, until the next `elseif`, `else`, or `end` keyword. If an `elseif` is encountered, the process repeats. If an `else` is encountered, a block is parsed, and no `elseif`s can come after it.
### While
A while statement consists of the keyword `while`, followed by an expression, and then by a `do` keyword. A block is parsed until the next `end`.
### Repeat
A repeat statement consists of the keyword `repeat`, followed by a block until the next `until`, after which an expression is parsed.
### Numerical For
# TODO

# Tokens
Whitespace in Quill is ignored, and serves only as a separator for tokens. Tokens are parsed in the order described below.

## Comment
If the character sequence `--` is encountered, the lexer will ignore the rest of the line. This is the only instance of significant whitespace in Quill.

## Block Comment
If the character sequence `--[[` is encountered, the lexer will ignore the rest of the characters until it find the character sequence `]]`, which it will also ignore.

## Number
If a digit (`0123456789`) is encountered, a number will be read. If the next character is an `x`, this will be read as a hexadecimal number. Otherwise, it will be read as a decimal number.
### Hexadecimal
Any of the hexadecimal digits (`0123456789ABCDEF`, case-insensitive) will be read after the character `x` and processed as a hexadecimal number.
### Decimal
Any number of digits will be read until the first decimal point (`.`), after which another number of digits will be read until the end of the number. If there is no decimal point, the number will be read as an integer.

## Identifier and Keywords
Any amount of identifier characters (`abcdefghijklmnopqrstuvwxyz0123456789_`)

List of all valid keywords:

	in if nil new elseif for end class
	self else true  function then enum
	break until const  local namespace
	false while return repeat using do

## String
When a quote is encountered (`"`), a string will be read. Any characters will be read until the first quote is encountered. However, characters can be escaped with a backslash (`\`) behind them. Any character after the backslash will be a literal character. Currently, this only serves the purpose of allowing the use of a quote and backslash inside of a string. There are no escape sequences currently. This **will** be changed in the very near future.

## Punctuation
Any one of the following characters will be read as punctuation: `.;,({[]})`

## Operator
Any number of the following characters will be read as one operator: `~:+-*/^&|!=<>%#`

## Things to note
Decimal numbers cannot start with a decimal point. A number written like this will not be parsed as a number: `.23`

Strings include any characters between the quotes. This includes newline characters. Beware, however, of differences in line endings between platforms. Currently, it keeps the ending that it was given. This behavior may be changed in the future.