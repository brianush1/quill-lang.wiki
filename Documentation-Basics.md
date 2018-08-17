# Documentation
## Hello, World!
Quill is designed as a dynamic object-oriented language. In Quill, all code must be put into functions, which are put into classes. Each class must be in its own file, and all the files must be inside a folder. Inside the project folder, there is a `.project` file, which defines which files are necessary for compilation. Here is a simple "Hello, World!" program:

	namespace Hello
	
	class Program
		
		function Main()
			System::Output:Log("Hello, World!")
			return 0
		end
		
	end

**NOTE:** `System::Output:Log` may be shortened into `Output:Log` by adding `using System` at the top of the file

And the accompanying `.project` file:

	{
		Files: {
			"Program.ql" -- Assuming your code is in a file called Program.ql
		},
		Dependencies: {"standard-lib"},
		EntryNamespace: "Hello"
	}

The `standard-lib` folder is assumed to be in the same directory as your project folder.