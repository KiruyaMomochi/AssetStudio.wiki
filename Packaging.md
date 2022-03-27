- See [Create a package (dotnet)](https://docs.microsoft.com/en-us/nuget/create-packages/creating-a-package-dotnet-cli]) for packaging guide.
- By default, when you use ProjectReference to Reference Project A into Project B under new-sdk project, it actually views the Project A as a nuget dependency. [Source](https://stackoverflow.com/questions/65800918/how-do-i-specify-a-project-reference-as-a-nuget-package-reference-when-publishin)

## Native DLL

### .NET Core

Basically: put native libraries unser `runtimes/<RID>/native/`, .net will magically find them (by building a runtime.json). When reference is needed, build a NuGet package.

- [Automatic native and managed DLLs extracting from Nuget Package - Stack Overflow](https://stackoverflow.com/questions/40104838/automatic-native-and-managed-dlls-extracting-from-nuget-package).
- [Guide for packaging C# library using P/Invoke to per-architecture and/or per-platform C++ native DLLs - Nuget](https://github.com/NuGet/Home/issues/8623)
- [Architecture-specific folders - Microsoft Docs](https://docs.microsoft.com/en-us/nuget/create-packages/supporting-multiple-target-frameworks#architecture-specific-folders)

### Xamarin - Android

- See [From a convention-based working directory](https://docs.microsoft.com/en-us/nuget/create-packages/creating-a-package#from-a-convention-based-working-directory) for directory convention
