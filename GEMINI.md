# IZYINS

This document provides instructions for building and running the `IZYINS` .NET console application.

## Prerequisites

*   [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)

## Building the Project

To build the project, navigate to the root directory containing the `IZYINS.sln` file and run the following command. This will restore all necessary dependencies and compile the source code.

```sh
dotnet build
```

## Running the Application

You can run the application in two main ways:

### 1. Using `dotnet run`

This command provides a convenient way to build and run the application in a single step. Execute the following command from the project's root directory:

```sh
dotnet run --project izyins/izyins.csproj
```

### 2. Running the Executable Directly

After a successful build, the compiled executable will be located in the `bin/` directory. You can execute it directly from the command line:

```sh
izyins\bin\Debug\net9.0\izyins.exe
```
