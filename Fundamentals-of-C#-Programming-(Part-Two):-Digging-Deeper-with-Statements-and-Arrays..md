# Fundamentals of C# Programming (Part Two): Digging Deeper with Statements and Arrays.

by [Charles Martins](https://www.linkedin.com/in/charles-o-martins/)

## Introduction 

![Statements in C#](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_4/statements%20in%20C%23.webp?raw=true)

So far, I’ve described what [.NET Core](https://github.com/Charles-O-Martins/technical-writing-portfolio/wiki/Getting-Started-with-.NET-Core:-Fundamentals-and-Setup) is and explained the [Concepts That Make Your “Hello World” a reality](https://github.com/Charles-O-Martins/technical-writing-portfolio/wiki/Fundamentals-of-C%23-Programming-(Part-One):-The-Concepts-That-Make-Your-%E2%80%9CHello-World%E2%80%9D-a-Reality).

In my last article, I discussed **datatypes**, **variables**, and **operators** in C# programming. Now, let’s move one step further into the fundamentals by exploring **Statements** and **Arrays**, two essential building blocks that define how your C# program executes logic and handles data collections.

In this article, I will explain: 

- [Expressions and Statements in C# Programming]() 
- [Types of Statements]()
- [Arrays in C# Programming]()
- [Types of Arrays]()
- [Common Array Properties and Methods in C#](url)

## Expressions and Statements in C#

### What is an Expression? 

An **expression** is a piece of code that produces a value. Expressions can include operands, variables, literals, and operators. When executed, they always evaluate to a single result. 

```csharp 
counter + 1
```
In this example: 
- `counter` is a variable. 
` `+` is an operator 
- The result is a new value: one greater than `counter` 

You can assign expressions to variables, use them in method calls, or nest them inside other expressions. 

**More Examples** 

```csharp 
5 * 2          // Evaluates to 10 (numeric value)
true && false  // Evaluates to false (logical value)
'a'            // Evaluates to the character 'a'
```
Expressions are generally grouped into three main types: 

|**Type**| **Description**| **Example**|
|--------|----------------|------------|
|**Arithmetic**|Performs mathematical operations| `x+y`, `x/2`|
|Logical| Evaluates conditions to `true` or `false`| `a>b`, `a&&b`|
|Character| Works with single characters | `'a'`, `'b'+1`|

>**Note**: Every expression evaluates to a value, but it doesn’t always perform an action. That’s what statements are for.

### What is a Statement?

![Statement and Expressions](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_4/statements%20and%20expressions.jpg?raw=true) 

A **statement** in C# is a complete instruction that tells the program to perform an action. Every C# program is a sequence of statements that the compiler executes in order.

A statement can declare variables, assign values, call methods, or control the program’s flow. Each statement ends with a semicolon (`;`).

**Example**
```csharp 
int number = 10;
Console.WriteLine(number);
```
This example includes two statements: 
1. Declares and intializes a variable `number`.
2. Prints the value of `number` to the console.

Statements can be:

- **Single-line**, like the one above

- **Compound**, consisting of multiple lines enclosed in curly braces `{ }`

## Types of Statements 

C# supports several types of statements: 

### 1. Declaration Statements

A **declaration statement** introduces a new variable or constant. You define its type and name (or let the compiler infer it using `var`).

```csharp
string greeting;
```
Here: 
- `string` defines the data type. 
- `greeting` is the variable name. 

### 2. Exception-handling Statements:

When a program encounters an error during execution, it **throws an exception**. Throwing an exception interrupts the normal program flow, signaling that an unexpected event occurred.
The runtime then looks for an **exception handler** to process the error.

![Exception-handling Statements](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_4/Exception%20Handling.webp?raw=true)

An **exception handler** identifies the type of error and either:

- Attempts to recover gracefully, or

- Terminates the program safely.

C# provides four key statements for exception handling:
`try`, `throw`, `catch`, and `finally`.

```csharp
try
{
    // Code that may throw an exception
}
catch (ExceptionType name)
{
    // Code that handles the exception
}
finally
{
    // Code that runs regardless of whether an exception occurs
}
```
- **try*: Defines a block of code to test for exceptions. 
- **catch**: Handles specific exceptions thrown in the `try` block. 
- **finally**: Executes cleanup code after `try` and `catch` blocks, even if an exception occurs. 
- **throw**: Used to raise an exception manually. 

### 3. Iteration Statements

Iteration statements execute one or more statements repeatedly until a specific condition is met.
Common iteration keywords in C# include `do`, `for`, `foreach`, `while`, `break`, and `continue`.

![iteration statements](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_4/Iteration%20statements.webp?raw=true)

#### The `do-while` Loop 

A `do-while`loop executes a block of code **at least once**, then repeats while the condition is true.

```csharp
int i = 1;

do
{
    Console.WriteLine(names[i]);
    i++;
}
while (i < names.Length);
```
This loop prints all names in an array until it reaches the end.

#### The `for` Loop
Use a `for` loop when the number of iterations is known.

```csharp
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(i);
}
```
Here, the loop starts at `0` and prints values up to `4`.

#### The `foreach` Loop

`foreach` loops through elements in an array or collection. 

```csharp
string[] cars = {"Volvo", "BMW", "Ford", "Mazda"};

foreach (string car in cars)
{
    Console.WriteLine(car);
}
```

### 4. Selection Statements 

Selection statements (also called conditional statements) control which block of code runs based on a condition. These conditions evaluate to `true` or `false`.

![Selection Statements](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_4/Selection%20Statements.webp?raw=true)

C# supports `if`, `if-else`, `if-else-if`, and `switch` statements.

#### The `if` Statement

Executes a block of code if a condition is true. 

```csharp
if (100 > 53)
{
    Console.WriteLine("100 is greater than 53");
}
```
In this code, if 100 > 53, then the statement within the {} is outputted.

#### The `if-else` Statement

Executes one block if the condition is true, and another if it’s false.

```csharp
int time = 23;

if (time < 16)
{
    Console.WriteLine("Good day.");
}
else
{
    Console.WriteLine("Good evening.");
}
```
Given that the time is not less than 16, then the output is Good evening.

#### The `if-else-if` Statement

Used for multiple conditions.

```csharp
int time = 23;

if (time < 12)
{
    greeting = "Good morning";
}
else if (time <= 16)
{
    greeting = "Good day";
}
else
{
    greeting = "Good evening";
}
```
The `if-else-if` structure checks three conditions in order:

- If `time` is less than 12, the program prints **Good morning**.

- If `time` is less than or equal to 16, it prints **Good afternoon**.

- Otherwise, it prints **Good evening**.

In this example, since `time` is `18`, the output will be:

```nginx
Good evening
```

#### Nested if Statements

You can place an if statement inside another to check multiple conditions.

![Nested-if statements](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_4/Nested-if%20statements.webp?raw=true). 

#### Switch Statements

A `switch` statement selects a code block to execute based on a specific value.

```csharp
int day = 4;

switch (day)
{
    case 4:
        Console.WriteLine("Thursday");
        break;
    case 5:
        Console.WriteLine("Friday");
        break;
    case 6:
        Console.WriteLine("Saturday");
        break;
    default:
        Console.WriteLine("Looking forward to the weekend!");
        break;
}
```
If no case matches, the `default` block executes.

### Jump Statements 

![Jump Statements](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_4/c-sharp-jump-statements-thumbnail.webp?raw=true)

**Jump statements** change the normal flow of a program.
C# provides five jump keywords: `break`, `continue`, `goto`, `return`, and `throw`.

- **break**: Terminates a loop when a condition is met.

*Example Usage*: `if (x == 5) break;`

- **continue**: Skips the current iteration of a loop and moves to the next one.

*Example*: `if (x % 2 == 0) continue`

- **goto**: Transfers control to a labeled statement within the same method.

*Example*: `goto Start;`

- **return**: Exits a method and optionally returns a value to the caller.

*Example*: `return sum;`

- **throw**: Manually raises an exception to signal an error.

*Example*: `throw new Exception("Error occurred");`


## Arrays in C# Programming 
![arrays](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_4/Arrays%20in%20C%23%20programming.webp?raw=true)

### What is an Array? 

An array is a collection of variables of the same data type stored in contiguous memory locations.

Each element is identified by an index, starting from `0`.

All elements of an array must be of the same type. An array’s rank determines the number of indices associated with each element. This rank is also known as the dimension of the array.

- **Single-dimensional arrays**: Have one rank.

- **Multi-dimensional arrays**: Have more than one rank.

- **Jagged arrays**: Contain elements that are themselves arrays.

An array’s number of dimensions is set when the array variable is declared.

```csharp
int [] myArray = new int[5];
```
In this example:

- `int[]` declares an array of integers.
- `myArray` is the name of the array available. 
- `new int[5]` creates a single-dimensional array that can hold five integer values.

By default, all elements in the array are initialized to 0, since integers are value types and have a default value of zero.

### Why Use Arrays? 

Arrays provide an efficient way to store and manage data. Here are the key reasons why arrays are widely used in C# programming:

- **Code optimization**: Arrays consume less memory, reduce CPU processing time, and improve performance.

- **Random access**: You can access any element directly using its index, without traversing the entire structure.

- **Easy traversal**: Elements can be accessed sequentially or randomly with simple loop constructs.

- **Data manipulation and sorting**: Arrays make it easy to add, modify, or delete elements by referencing their indices.

- **Sorting efficiency**: Arrays support efficient sorting and searching operations. Many algorithms, such as QuickSort and MergeSort, are optimized for array-based data.

### One-Dimensional Arrays

A **one-dimensional array** is the simplest form of an array in C#. Data is stored linearly in a row, and each element can be accessed by specifying its index.

You can declare a one-dimensional array using a single set of square brackets (`[]`).

```csharp
// Declare an array
int[] age;

// Allocate memory for the array
age = new int[5];
```
The `new` keyword is used to create an instance of the array.
In the example above, an array with **five elements** is created.
The indices of these elements are **0, 1, 2, 3, and 4**.

**Example**: **Accessing Array Elements**

You can access or modify array elements using their indices. For example, to access the first element of an array:

```csharp
int[] numbers = new int[5] { 1, 2, 3, 4, 5 };
int firstNumber = numbers[0];
```
In this example, firstNumber holds the value **1**, which corresponds to the element at index **0**.

![1d-array](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_4/Array%202.webp)

### Multi-Dimensional Arrays

C# supports **multi-dimensional arrays **that can have up to **32 dimensions**.These arrays are often referred to as **rectangular arrays** because each row has the same length.

### Declaration

A multi-dimensional array is declared using square brackets (`[]`), with **commas** indicating the number of dimensions.

```csharp
int[,] multiarr = new int[3, 3] {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```
In the example above:

- The array has **two dimensions** (indicated by one comma).

- It contains **three rows **and **three columns**.

### Accessing Elements

To access or modify an element, specify both the row and column indices:

```csharp
multiarr[0, 1] = 4;
```
This updates the element at **row 0**, **column 1 **to the value `4`.

> **Note**: A **three-dimensional array** can be thought of as an array of two-dimensional arrays.

To learn more, see the[ C# Array documentation.](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/arrays)

![Multidirectional Arrays](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_4/3D%20arrays.webp?raw=true)

### Jagged Arrays: 

A **jagged array** is an array of arrays, where each sub-array can have a different length. Jagged arrays are useful when you need to store a collection of arrays that don’t share the same size.

#### Declaration and Initialization

Jagged arrays are declared using two sets of square brackets`[][]`.

```csharp
int[][] jagArr = new int[3][];

jagArr[0] = new int[2] { 1, 2 };
jagArr[1] = new int[3] { 3, 4, 5 };
jagArr[2] = new int[4] { 6, 7, 8, 9 };
```
In this example:

- jagArr is a jagged array with **three sub-arrays**.

- Each sub-array has a different length.

### Accessing Elements

You can access and display the elements of a jagged array using **nested loops**:

```csharp
int[][] jagArray = new int[2][] {
    new int[3] { 1, 2, 3 },
    new int[4] { 4, 5, 6, 7 }
};

for (int i = 0; i < jagArray.Length; i++) {
    for (int j = 0; j < jagArray[i].Length; j++) {
        Console.WriteLine(jagArray[i][j]);
    }
}
```
This code iterates through each sub-array and prints its elements.

![Jagged Array](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_4/Jagged%20Arrays.webp?raw=true)

#### Key Difference

Unlike multi-dimensional arrays, **jagged arrays** can have rows of **unequal lengths**, making them more memory-efficient when data rows vary in size.

## Common Array Properties and Methods in C#

Arrays in C# come with several built-in **properties** and **methods** that make data manipulation easier and more efficient.

Assume your array is named `arrayName`. The following are commonly used properties and methods:

|Property/Method|Description|Default/Example|
|-------------------|------------------------|------------|
| `arrayName.IsFixedSize` | Returns a Boolean value that indicates whether the array has a fixed size. | Always `true` for arrays. |
|`arrayName.IsReadOnly`| Returns a Boolean value that shows whether the array is read-only.| Default is `false`.|
|`arrayName.Length`|Returns the total number of elements across all dimensions of the array.|`int length = arrayName.Length;`|
|`arrayName.Rank`|Returns the number of dimensions in the array (its rank).|`1`for one-dimensional arrays|
|`arrayName.BinarySearch()`| Searches a **sorted one-dimensional array** for a specific value using a binary search algorithm.|`int index = arrayName.BinarySearch(arrayName, 42);`|
|`arrayName.ConvertAll`|Converts an array of one type to another type.|`string[] strArr = arrayName.ConvertAll(intArr, x => x.ToString());`|
|`arrayName.ForEach()`| Performs a specified action on each element in the array.|`arrayName.ForEach(numbers, n => Console.WriteLine(n * n));`|

> **Note**: The `Array` class in C# also includes methods for sorting, reversing, and finding indices. You can explore more [properties of an array](https://youtu.be/ygNmM9p7gVw?si=RngNmOvvm_Dgiv-z). 

## Conclusion

That brings us to the end of this article: a detailed look at arrays and their key features in C#.
As next steps, we will be building a C# project to showcase all we've learnt so far. 

👉 Stay tuned, and follow my [Medium page](https://medium.com/@martinscharles561) for more articles on C# programming and other developer fundamentals.

## References

BairesDev. (n.d.). C# development company. Retrieved October 13, 2025, from [https://www.bairesdev.com/technologies/c-sharp/](https://www.bairesdev.com/technologies/c-sharp/#:~:text=Developed%20by%20Microsoft%20in%202000)

Charles, M. (2023). Getting started with .NET Core: Fundamentals and setup. Medium. Retrieved from https://medium.com/@martinscharles561/getting-started-with-dotnet-core-fundamentals-and-setup-a5ba7676b16

Doherty, E. (2020). What is object-oriented programming? OOP explained in depth. Educative. Retrieved from https://www.educative.io/blog/object-oriented-programming

Great Learning. (2022). C# vs C++: Differences and similarities between C# & C++. Great Learning Blog. Retrieved from [https://www.mygreatlearning.com/blog/c-sharp-vs-cpp/](https://www.mygreatlearning.com/blog/c-sharp-vs-cpp/#:~:text=Both%20C%2B%2B%20and%20C%23%20have)

Microsoft. (n.d.). C# programming with Visual Studio Code. Microsoft Learn. Retrieved October 13, 2025, from https://code.visualstudio.com/docs/languages/csharp

Microsoft. (n.d.). Learn how it works — Training module. Microsoft Learn. Retrieved October 13, 2025, from https://learn.microsoft.com/en-us/training/modules/csharp-write-first/3-how-it-works

W3Schools. (n.d.). C# data types. Retrieved October 13, 2025, from https://www.w3schools.com/cs/cs_data_types.php

W3Schools. (n.d.). C# variables. Retrieved October 13, 2025, from https://www.w3schools.com/cs/cs_variables.php

W3Schools. (n.d.). History of C#. Retrieved October 13, 2025, from https://www.w3schools.in/csharp/history-of-csharp

  
