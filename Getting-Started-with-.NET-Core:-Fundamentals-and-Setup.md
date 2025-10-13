# Getting Started with .NET Core: Fundamentals and Setup

by [Charles Martins](https://www.linkedin.com/in/charles-o-martins/)

![Net Core](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_2/Net%20Core.webp)

## Introduction

Are you unsure if .NET Core is the right technology for you? You're not alone. Many software developers have had the same questions when they started learning about software technologies. Finding answers might have taken longer for many of them, but not you. 

This article provides all the key information you need to understand .NET Core and get started quickly. 

### What You'll Learn

In this article, you'll learn: 

> [The difference between .NET Core and the .NET Framework](#)
> 
> [What .NET Core is and how it works](#)
>
> [How to set up .NET Core on Windows](#)
> 
> [Basic .NET Core commands](#)
> 
> [The possibilities of .NET Core for software developers](#)

![.NET Core vs .NET Framework](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_2/NET-Core-vs.-.NET-Framework.jpg)

### What Does .NET Mean?

The term “.NET” is short for **Network**. It was first used as a **top-level domain (TLD)** on the internet, similar to `.com`, `.org`, `.edu`, `.gov`, and `.mil`. TLDs were created to make it easier for users to find websites without needing to remember IP addresses.

In software development, **.NET** is also the name of a software framework created by Microsoft. It provides a runtime environment, libraries, and tools for building applications.

## .NET Framework vs. .NET Core

The **.NET Framework** is Microsoft’s original development platform for building Windows applications. It compiles and runs programs written in languages such as **C#** and **Visual Basic** (VB.NET). Applications built with the .NET Framework run only on Windows, so they aren’t cross-platform.

The **.NET Core platform**, on the other hand, was introduced by Microsoft in 2014 as an open-source, cross-platform successor to the .NET Framework. Unlike the .NET Framework, .NET Core runs on Windows, Linux, and macOS. It supports major languages like C# and F#, and it’s optimized for cloud-based and modern web applications.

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

![Net Developer](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images_2/Net%20Developer.webp)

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



