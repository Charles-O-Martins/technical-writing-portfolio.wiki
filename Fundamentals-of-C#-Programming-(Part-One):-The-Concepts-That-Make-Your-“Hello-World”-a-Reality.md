# Fundamentals of C# Programming (Part One): The Concepts That Make Your “Hello World” a Reality

by [Charles Martins](https://www.linkedin.com/in/charles-o-martins/)

## Introduction

In a previous article, [Getting Started with .NET Core](https://github.com/Charles-O-Martins/technical-writing-portfolio/wiki/Getting-Started-with-.NET-Core:-Fundamentals-and-Setup), we explored what .NET Core is and how it supports programming languages like **C#**, **Visual Basic**, and **F#**. These languages power a wide range of applications across industries worldwide. 

Among them, **C#** (pronounced "C-Sharp") remains the most popular one with about **6.5 million developers** using it globally.

This guide introduces you to the **fundamentals of C#**. By the end of this article, you will have learnt the following: 

>[A brief history of C#](#A-Brief-History-of-C)
>
> [Key features and Uses of C# programming](#Key-features-of-C-programming-and-its-uses)
>
> [How to write and run your first C# code](#Writing-Your-First-C-Code-in-Visual-Studio-Code) 
>
> [The Syntax and structure of a C# program](#Syntax-of-C-Programming)
> 
> [Core concepts: **data types**, **variables**, and **operators**](#Datatypes-Variables-and-Operators)

## A Brief History of C#

![Ander Hejlsberg](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/Anders%20Hejlsberg.webp)

C# was invented by [Anders Hejlsberg](https://www.linkedin.com/in/ahejlsberg/) ( the man in the picture above). C# was derived from an earlier programming language called **C**. Many developers often ask whether **C#** and **C++** are similar. The answer is **not entirely**. While both share similar syntax, their features, compilation processes, and abstraction levels differ significantly.

### C# vs C++

C# is a high-level, object-oriented programming language, compiled by Roslyn into [intermediate-level language ](https://www.geeksforgeeks.org/cil-or-msil-microsoft-intermediate-language-or-common-intermediate-language/). This IL code is then processed by the JIT (Just-in-time) compiler into machine code at runtime.

C++, on the other hand, is an intermediate-level language that combines both high-level and low-level programming features. It compiles directly into machine code, offering greater control over memory and system resources, but at the cost of complexity.

### Origins of C# 

C# was created in 2000 to meet the growing demand for building modern, high-performance web applications. At the time, C++ and Visual Basic were widely used, but they struggled to efficiently support large-scale, web-based systems. C# was developed to bridge that gap, combining the simplicity of Visual Basic with the performance capabilities of C++.

When Microsoft introduced C# with the .NET Framework in 2002, it was a closed-source technology. A decade later, Microsoft opened the ecosystem with the release of Visual Studio Code, the Roslyn compiler, and the unified .NET platform, making C# fully open-source and cross-platform.

### C# Today

Over the years, C# has continued to evolve. Each version has introduced new features to improve performance, developer productivity, and cross-platform compatibility. The latest version, **C# 12.0**, includes modern programming enhancements that make it one of the most versatile and widely used languages today.

## Key features of C# programming and its uses

![Csharp-Features](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/c_features.webp)

### What is C#? 

C# belongs to a family of **object-oriented programming (OOP)** languages. This means that C# is designed using the concept of classes and objects, which helps developers structure code into reusable, maintainable concepts. There are other paradigms of programming languages, like: 

- **Procedural programming** – focuses on step-by-step execution of instructions.

- **Structured programming** – emphasizes clear and logical program flow.

- **Functional programming** – relies on the use of mathematical functions and immutability.
 
In OOP, software is structured into reusable blocks called **classes**, which serve as blueprints for creating **objects** (specific instances of data and behavior).

### Why Developers Use Object-Oriented Languages Like C#

C# and other OOP languages are highly efficient for designing and maintaining modern software because they support:

- **Reusability** – code can be reused across projects.

- **Encapsulation** – protects data by restricting direct access.

- **Inheritance** – allows new classes to adopt features from existing ones.

- **Polymorphism** – enables one interface to represent different data types.

- **Modularity** – divides programs into logical, independent parts.

(*You’ll learn more about these OOP concepts in another article.*).

### Common Uses of C#

Although C# can perform many tasks, here are three major areas where it is commonly used: 

|Use Case| Description|
|--------|------------|
|**Web Development**|Build web applications and dynamic websites using frameworks like ASP.NET Core.|
|**Desktop Applications**|Create Windows-based applications that integrate seamlessly with Microsoft’s ecosystem.|
|**Game Development**|Develop games using the Unity Engine, which uses C# as its primary scripting language.|

C# is also a type-safe language. This means that data types can only interact in ways that are explicitly defined, helping prevent common programming errors.

**For example**:

```csharp
int x = 10; 
x = "Hello"; // ❌ Error: cannot assign a string to an integer
```
This strict typing prevents errors and makes programs more reliable. 

### How C# Works

C# runs on the **.NET platform**, and like other .NET languages, it’s executed through the **Common Language Runtime (CLR)**, a virtual execution system.

Here’s a simplified view of the process:

1. **Compilation**: The **Roslyn compiler** converts C# source code into **Intermediate Language (IL)** code.

2. **Execution**: The **CLR** takes the IL code and uses **Just-In-Time (JIT) compilation** to convert it into **machine code** that your computer can execute.

In addition to execution, the CLR provides several key runtime services, including:

- **Automatic garbage collection** - manages memory efficiently.

- **Exception handling** – handles runtime errors gracefully.

- **Resource management** – optimizes system resource allocation.

## Writing Your First C# Code in Visual Studio Code

**Prerequisite:** Make sure you have **[Visual Studio Code](https://code.visualstudio.com/download)** installed on your laptop. 

### **Step 1: Create a New Folder**

1. Open your already installed **VS Code**.
2. Click **File → Open Folder** (or press `Ctrl + K` followed by `Ctrl + O`).
3. Create a new folder and name it something like **Coding with C#**.
4. Open the folder in VS Code. 

![Visual Code](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/Visual%20Studio%20Code.JPG?raw=true)

### **Step 2: Install Required Extensions**

To run C# code in VS Code, you need two extensions: 

- **.NET Runtime Install Tool**
- **C# Dev Kit**

To install them:

1. Go to the **Extensions** tab (on the left sidebar).

2. Search for each extension by name.

3. Click **Install** for both.

![Install Extensions](http://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/C%20Dev%20Kit.JPG?raw=true)

![NET Install Tool](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/Install%20NET%20tool.JPG?raw=true)

Once installed, VS Code is ready to run and build C# projects.

### Step 3: Create a New Console Application 

Now, let’s create your first C# project.

1. Open a **new terminal** in VS Code.

2. Type the command below and press **Enter**:

```bash 
dotnet new console
```

This creates a new console application inside your folder. 

![dotnet new console](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/dotnet%20console%20new.JPG?raw=true)

3. Next, build the project to ensure all dependencies are set up: 

```bash 
dotnet build 
```
![dotnet build](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/dotnet%20build.JPG?raw=true)

4. You’ll see a file called Program.cs — open it. It already contains code to print your first message:

```csharp
Console.WriteLine("Hello, World!");
```
![Program CS](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/program.cs)

5. To run the program, type the following command in your terminal and press Enter:

```bash
dotnet run
```
You should now see the message Hello, World! displayed in your terminal. 

### Step 4: Understanding Case Sensitivity

C# is **case-sensitive**, meaning capitalization matters. 

For example: 

```csharp
console.writeline("Hello World");  // ❌ Incorrect
Console.WriteLine("Hello World");  // ✅ Correct
```
If you misspell commands or use the wrong case, C# will show an error message.

Just like that, you've written and run your first C# program! 

Now, let's break down this code to help you understand how C# syntax works.

## Syntax of C# Programming 
![Syntax of C#](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/Syntax%20of%20C3.webp?raw=true)

Look at the block of code below. This is a typical C# code snippet to print "Hello, World! **".**. Let's break down what each line means and why it's important to the C# syntax. 

```csharp

using System;

class Program {
    public static void Main(string[] args) {
        Console.WriteLine("Hello World");
    }
}

```
### Line-by-Line Explanation 

This is the basic structure of every C# program. 

![C# class structure](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/Basic%20C%23%20structur.png?raw=true)

#### Line !: 

`using System; — C# includes predefined libraries containing important classes and functions like `Console`. The `using System` statement allows access to these libraries.

> **Note**: In .NET5 and later versions, you may not always need to declare this explicitly. 

#### Line 2: 

An empty whitespace line. C# ignores whitespace, but adding spaces improves code readability.

#### Line 3: 

`class Program` defines a class named `Program` that holds the data and methods that give your program functionality. 

#### Line 3–7:
Curly braces `{ }` mark the beginning and end of a block of code.

#### Line 4:
`public static void Main(string[] args)` — This is the **entry point** of every C# program.

- `public static void` are keywords you’ll use frequently.

- `(string[] args)` means the `Main` method can accept an array of string arguments.

#### Line 5:
`Console.WriteLine("Hello World");`

- `Console` is a class under the `System` namespace.

- The dot (`.`) operator gives access to its `WriteLine` method.

- The argument `"Hello World"` is a string enclosed in double quotes.

- Every statement ends with a semicolon (`;`).

#### Lines 6–7:
Closing curly braces that end your code blocks.

> Always close your braces properly to prevent syntax errors.

### Quick Tip 

Statements are grouped into **methods**, methods into **classes**, and classes into **namespaces**.

Keywords like `public`, `class`, and `void` have special meaning to the compiler and cannot be redefined. 

## Datatypes, Variables and Operators

For simplicity, we’ll highlight only the basics here. 

### Datatypes 

![Datatypes](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/Datatypes.webp?raw=true)

C# is a **strongly typed** language, meaning you must declare the data type for every variable. It uses a **Common Type System (CTS)**, meaning all data types (even primitives like integers) are subclasses of `System.Object`.

There are two main data type categories: 

1. **Value Types**
These store data directly within their own memory allocation.

Examples include:

`bool`, `char`, `int`, `double`, `enum`, and `struct`.

```csharp
int primeNumber = 3;
```
Value types are automatically initialized after they are declared. Each value type has a default value, because value types cannot exist without data.

![Value types](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/Vtypes.webp?raw=true)

2. **Reference Types**

These stores a **reference (address)** to the actual data, not the data itself. 

Examples include: 

`string`, `array`, `interface`, `delegate`, and `class`. 

```csharp
ClassName objectName = new ClassName();
```
Reference types must be **initialized manually** using the new keyword. Their default value is `null`.

![reference types](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/reference%20types%20in%20C%23.webp?raw=true)

### Variables

A **variable** is a named storage location in memory used to store data values.

In C#, you must declare the variable type and name before assigning it a value. This requirement makes C# a statically typed language, meaning that variable types are determined at compile time, not at runtime.

Here, 

```csharp
int score = 20; 
```
- `int`→ data type
- `score` → variable name
- `20` → value assigned

You can also let the compiler infer the type using `var`:

```csharp
var i = 5; // inferred as int
```
Common variable types:

- `int` – whole numbers (e.g., 123, -123)

- `double` – decimal numbers (e.g., 12.34, -12.34)

- `char` – single characters (e.g., 'a', 'd')

- `bool` – true or false values

- `string` – text (e.g., "Hello World")

### Operators

Operators are symbols or characters that perform mathematical or logical actions on operands. Operators are used to manipulate values in a program. 

For example:

```csharp
x + y  // addition operator
```
C# supports a wide range of operators. They are grouped into classes based on the actions they perform. There are, however, three broad classes: unary, binary, and ternary.

![Operators](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_3/operator%20types.webp?raw=true)

1. **Unary Operator**

It needs only one operand and an operator. For example, increasing (++) the value of a variable (a single operand).

```csharp
i++;  // increments i by 1
```

2. **Binary Operator**

It needs at least two operands and one operator. For instance, the assignment (=) of a value to a variable (two operands).

```csharp
string name = "Charles";
```

3. **Ternary Operators**

The conditional operator (`?:`) is used in if-else expressions to evaluate whether a condition is true (`?`) or false (`:`). It returns one value if the condition is true and another if it is false.

For example:

```csharp
int x = 10;
int y = 20;
int result = (x > y) ? x : y;
Console.WriteLine(result);
```

**Output**:

```
20
```

In this example, the operator checks whether `x` is greater than `y`. If true, it returns `x`; otherwise, it returns `y`.

The ternary operator provides a shorthand way to write an if-else statement. However, they are not interchangeable in that way. However, there are a few differences that show up in the way they are used. 

|**Feature**|**Conditional Operator**|**If-else Statement**|
|-----------|------------------------|---------------------|
|**Syntax style**|Compact, single line|Multi-line block|
|**Readability**|Best for simple conditions|Clearer for complex logic|
|**Return type**|Returns a value|Executes a statement block|
|**Use case**|Simple assignments or expressions|Complex branching and logic|

> **Note**: Use the conditional operator for concise, single-condition evaluations.
Use if-else when handling multiple conditions or executing larger code blocks.

### Conclusion 

This article introduced the fundamentals of C# programming, including its history, features, syntax, and basic concepts like data types, variables, and operators.

> **Next up**: [Fundamentals of C# Programming (Part Two): Digging Deeper with Statements and Arrays](https://github.com/Charles-O-Martins/technical-writing-portfolio/wiki/Fundamentals-of-C%23-Programming-(Part-Two):-Digging-Deeper-with-Statements-and-Arrays.)

If you found this helpful, you can follow my [Medium page](https://medium.com/@martinscharles561)for more articles like this. You can also join my [C# Programming Fundamentals list](https://medium.com/@martinscharles561/list/c-programming-fundamentals-73eb132c6710) to stay updated on new posts.

## References 

Charles, M. (2023). Getting Started with dotNET Core: Fundamentals and Setup. Available at: https://medium.com/@martinscharles561/getting-started-with-dotnet-core-fundamentals-and-setup-a5ba7676b16

C# Data Types. Available at: https://www.w3schools.com/cs/cs_data_types.php.

C# Development Company | BairesDev. Available at: https://www.bairesdev.com/technologies/c-sharp/#:~:text=Developed%20by%20Microsoft%20in%202000.

C# programming with Visual Studio Code. [online] Available at: https://code.visualstudio.com/docs/languages/csharp.

C# Variables. [online] Available at: https://www.w3schools.com/cs/cs_variables.php.‌

Doherty, E. (2020). What is Object Oriented Programming? OOP Explained in Depth. Educative: Interactive Courses for Software Developers Available at: https://www.educative.io/blog/object-oriented-programming.

History of C#. Available at: https://www.w3schools.in/csharp/history-of-csharp.

Learn how it works — Training. Available at: https://learn.microsoft.com/en-us/training/modules/csharp-write-first/3-how-it-works

Learning, G. (2022). C# vs C++: Differences and Similarities Between C# & C++. Available at: https://www.mygreatlearning.com/blog/c-sharp-vs-cpp/#:~:text=Both%20C%2B%2B%20and%20C%23%20have
