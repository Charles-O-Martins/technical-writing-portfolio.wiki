# Getting Started with .NET Core: Fundamentals and Setup

by [Charles Martins](https://www.linkedin.com/in/charles-o-martins/)

![Net Core](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_2/dotnet.avif?raw=true)

## Introduction

Are you unsure if .NET Core is the right technology for you? You're not alone. Many software developers have had the same questions when they started learning about software technologies. Finding answers might have taken longer for many of them, but not you. 

This article provides all the key information you need to understand .NET Core and get started quickly. 

### What You'll Learn

In this article, you'll learn: 

> [The difference between .NET Core and the .NET Framework](#NET-Framework-vs-NET-Core)
> 
> [The possibilities of .NET Core for software developers](#Why-Developers-Choose-NET-Core)
>
> [What .NET Core is and how it works](#Core-Components-of-NET-Core)
>
> [How to set up .NET Core on Windows](#Setting-Up-NET-Core)
 



![.NET Core vs .NET Framework](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_2/NET-Core-vs.-.NET-Framework.jpg?raw=true)

### What Does .NET Mean?

The term “.NET” is short for **Network**. It was first used as a **top-level domain (TLD)** on the internet, similar to `.com`, `.org`, `.edu`, `.gov`, and `.mil`. TLDs were created to make it easier for users to find websites without needing to remember IP addresses.

In software development, **.NET** is also the name of a software framework created by Microsoft. It provides a runtime environment, libraries, and tools for building applications.

## .NET Framework vs .NET Core

The **[.NET Framework](https://learn.microsoft.com/en-us/dotnet/framework/)** is Microsoft’s original development platform for building Windows applications. It compiles and runs programs written in languages such as **C#** and **Visual Basic** (VB.NET). Applications built with the .NET Framework run only on Windows, so they aren’t cross-platform.

The **[.NET Core platform](http://learn.microsoft.com/en-us/dotnet/core/introduction)**, on the other hand, was introduced by Microsoft in 2014 as an open-source, cross-platform successor to the .NET Framework. Unlike the .NET Framework, .NET Core runs on Windows, Linux, and macOS. It supports major languages like C# and F#, and it’s optimized for cloud-based and modern web applications.

#### Difference between .NET Framework and .NET Core

| Feature | .NET Framework | .NET Core |
|---------|----------------|-----------|
|**Release Year**| 2002 |  2014 |
|**Platform Support**| Windows only | Cross-platform (Windows, Linux, macOS)|
|**App Types Supported**| Windows Forms, WPF, ASP.NET, and WCF | ASP.NET Core, Console, Web, Cloud, and Microservices |
|**Language Support**| C#, VB.NET | C#, F#, VB.NET (with reduced focus on VB) |
|**Cloud Support**| Limited | Built for cloud-native development |

> **Note: .NET Core isn’t a programming language. It’s a platform for building and running applications.**

Since the release of .NET 5.0, Microsoft has unified the ecosystem under the single name .NET, removing the "Core" label. 

### Which One Should You Use?

Both the **.NET Framework** and **.NET** (formerly **.NET Core**) are still supported by Microsoft.
However, most developers now prefer .NET because it’s:

- **Cross-platform**

- **Fast and lightweight**

- **Easier to maintain**

- **Optimized for cloud and web development**

The **.NET Framework** is still a good choice for maintaining **legacy or Windows-only applications.**

Although the .NET Framework has its own benefits, this article focuses only on .NET Core

## .NET Core 

#### Why .NET Core? 

![Net Developer](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_2/Net%20Developer.webp?raw=true)

.NET Core quickly gained popularity for several key reasons:

- **Open source**: .NET Core is fully open source, supported by an active community of developers who continuously contribute features, fixes, and performance improvements.

- **Rapid development**: The open model allows Microsoft and the community to release updates and new versions frequently, keeping the platform modern and stable.

- **Version growth**: Over the years, .NET Core has evolved significantly. The latest version is .NET 9.0, though many developers prefer .NET 8.0 (LTS) for its long-term support and reliability.

In this article, we’ll use .NET 8.0 (LTS) for setup and examples.

#### Why Developers Choose .NET Core

.NET Core offers several advantages that make it a popular choice among developers.

1. **Easy to use**

.NET Core is **cross-platform** and easy to work with. Its tools, libraries, and detailed documentation simplify software development on any operating system. Thanks to its active developer community, newcomers can easily find help, examples, and troubleshooting advice.

2. **High performance with JIT compilation**

.NET Core delivers strong performance, especially under high-traffic workloads.
It uses Just-In-Time (JIT) compilation, a component of the Common Language Runtime (CLR), to execute code efficiently across multiple platforms. This results in faster startup times and better overall performance for .NET applications.

3. **Cloud-ready by design**

.NET Core is cloud-ready by design. You can easily deploy your applications to platforms like Microsoft Azure or AWS for scalable, secure, and reliable performance.

4. **Versatile for different app types**

.NET Core supports a wide range of application types, including:

- Mobile apps
- Microservices
- Games
- Internet of Things (IoT) apps
- Desktop apps
- TV and wearable (watch) apps
- Machine learning applications

This versatility makes .NET Core a flexible platform for both enterprise and personal projects.

#### Where .NET Core is Used 

Learning .NET Core opens up a wide range of opportunities across different industries. Its cross-platform, high-performance, and secure design makes it a top choice for building scalable and reliable applications.

Below are some major industries that use .NET Core:

- **Healthcare**

Healthcare organizations use .NET Core to develop secure, data-driven systems for managing patient records, appointments, and diagnostics.
Applications built with .NET Core support interoperability, data security, and integration with existing hospital management systems.

- **Enterprise and Business**

Many enterprises and e-commerce companies use .NET Core to power web and mobile applications that support daily operations.
Its modular architecture and cloud compatibility make it ideal for large-scale business platforms.

- **Big Tech**

Leading technology companies—including Microsoft, Cisco, Intel, and J.P. Morgan—use .NET Core for internal tools and customer-facing products.
Its flexibility and performance make it a strong choice for enterprise-grade solutions.

- **Fintech**

Banks, financial services, and payment platforms use .NET Core to build secure, high-performance, and transaction-heavy applications.
The framework’s reliability helps meet strict compliance and uptime requirements in the financial industry.



## Core Components of .NET Core? 
![core components of .NET](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_2/.NET%20Core%20comp.jpg?raw=true)

.NET Core is made up of a **runtime**, **libraries**, and **development tools** that work together to support multiple programming languages such as **C#**, **Visual Basic**, and **F#**.

The four major components of the .NET Core framework are:

- **CoreCLR**

- **CoreFX**

- **CLI tools**

- **Roslyn**

### 1. CoreCLR 

**CoreCLR** is the **runtime** for .NET Core. It serves as the **execution engine** that runs the code in .NET Core. 

The **Common Language Runtime (CLR)** simplifies the design of components and applications whose objects interact across languages. It does this by:

- **Managing object layouts and references**

- **Locating and loading classes**

- **Resolving method invocations**

- **Generating native code**

- **Enforcing security**

- **Setting runtime context boundaries**

The CLR also includes key features such as:

- **Just-In-Time (JIT) compilation** for converting intermediate language (IL) to native code at runtime.

- **Garbage collection**, which automatically manages memory allocation and cleanup.

### 2. CoreFX

**CoreFX** is the **set of foundational libraries** that provides the functionality for .NET Core applications. Developers can include only the libraries needed for their projects, making applications more lightweight and modular. 

It provides APIs for tasks such as: 

- File and Network I/O
- Collections and data types 
- Networking 
- Data transfer
- XML and JSON serialization 
- Security and cryptography

These libraries form the base of most .NET Core applications and make cross-platform development consistent.

### 3. CLI Tools

The **Command-Line Interface (CLI)** provides tools for building, running, and publishing .NET applications from the terminal.

You can use the **.NET CLI** to create projects, manage dependencies, build, and deploy applications.
It follows the command structure:

```bash 
dotnet <command> <argument> <option>
```

**Example:**

```bash 
dotnet build
```
This command compiles your application and all of its dependencies into executable code.

### 4. Roslyn

**Roslyn** is the **.NET compiler platform** for C# and Visual Basic. It provides rich code analysis APIs that make it easier to:

- Analyze, refactor, and generate source code

- Integrate compiler features directly into development tools (like Visual Studio and VS Code)

Roslyn powers modern code editors with intelligent features such as **syntax highlighting, auto-completion, and real-time error detection.**

## Setting Up .NET Core 

![setting up dotNET Core](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_2/Desktop-setup.jpg?raw=true)

### Check if .NET is installed 

Before installing .NET Core, verify whether it’s already installed on your system. To do this: 

1. Open your **Command Prompt** by typing `cmd` in your Windows search bar and pressing **Enter**

2. In the terminal, type the  following command and press **Enter**:

```bash 
dotnet
```
If .NET is installed, you'll see information about available SDKs and runtimes displayed in your console. 

If you receive a message like: 

```kotlin 
'dotnet' is not recognized as an internal or external command
```
This means that .NET is not installed on your system. 

### Install .NET SDK 

If .NET isn't installed, you'll need to download the **.NET SDK** (Software Development Kit). 

1. Visit the official [.NET download page](https://dotnet.microsoft.com/en-us/download).
2. Choose your operating system (Windows, macOS, or Linux). 

![Download .NET](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_2/Download%20.NET.JPG?raw=true)

3. Download and run the installer for the **[.NET 8.0 SDK (LTS)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)** version.

4. Follow the installation prompts to complete setup. 

![install dotnet](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_2/install%20dotnet.JPG?raw=true)

> **Note:** Long-Term Support (LTS) versions, like .NET 8, are recommended for most developers because they offer stability and extended support. 

### Verify the Installation

After installation, verify your setup by checking the installed .NET version:

```bash 
dotnet --version
```
You’ll see an output similar to:

![cmd](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_2/cmd%20dotnet.JPG?raw=true)

This confirms that .NET is installed and ready to use.

### Explore Available Commands

You can list all available .NET CLI commands by running:

```bash 
dotnet --help
```
This displays a list of SDK commands and options for building, running, publishing, and managing .NET projects.

## Next Steps 

Congratulations! You’ve successfully completed your .NET setup and executed your first commands. Next, you can start building applications using C#, one of .NET’s core languages.

> Next Up: [C# Fundamentals]()

## References

1. What Is a .NET Developer? Explore the .NET Developer Career Path.” Noble Desktop.
https://www.nobledesktop.com/careers/net-developer#related-careers

2. “Why Use the .NET Platform? Top Benefits For 5 Industries.” BairesDev.
https://www.bairesdev.com/net/benefits/

3. Chand, M. “What Is .NET Core?” CSharpCorner.
https://www.c-sharpcorner.com/article/what-is-dot-net-core/#:~:text=modular%2C%20and%20flexible.-
.

4. “What makes .NET Core? — Learn C# in 7 Days [Book, O’Reilly].”
https://www.oreilly.com/library/view/learn-c-in/9781787287044/46e740c3-3be5-42c8-b813-d51fa9e3782e.xhtml#:~:text=NET%20Core%3F-

5. “Microsoft .NET and .NET Core — Microsoft Lifecycle.” Microsoft Learn.
https://learn.microsoft.com/en-us/lifecycle/products/microsoft-net-and-net-core

