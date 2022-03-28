- See [Create a package (dotnet)](https://docs.microsoft.com/en-us/nuget/create-packages/creating-a-package-dotnet-cli]) for packaging guide.
- By default, when you use ProjectReference to Reference Project A into Project B under new-sdk project, it actually views the Project A as a nuget dependency. [Source](https://stackoverflow.com/questions/65800918/how-do-i-specify-a-project-reference-as-a-nuget-package-reference-when-publishin)

## Native DLL

Reference [ja]: [DllImport クロスプラットフォーム nuget パッケージ作成方法(unitypackage もあるよ！)](https://qiita.com/TNaruto/items/ac36d87fed07e80ee8be)

### .NET Core

Basically: put native libraries unser `runtimes/<RID>/native/`, .net will magically find them (by building a runtime.json). When reference is needed, build a NuGet package. For full rid list see [runtime.json in dotnet/runtime](https://github.com/dotnet/runtime/blob/main/src/libraries/Microsoft.NETCore.Platforms/src/runtime.json).

- [Automatic native and managed DLLs extracting from Nuget Package - Stack Overflow](https://stackoverflow.com/questions/40104838/automatic-native-and-managed-dlls-extracting-from-nuget-package).
- [Guide for packaging C# library using P/Invoke to per-architecture and/or per-platform C++ native DLLs - Nuget](https://github.com/NuGet/Home/issues/8623)
- [Architecture-specific folders - Microsoft Docs](https://docs.microsoft.com/en-us/nuget/create-packages/supporting-multiple-target-frameworks#architecture-specific-folders)

#### Linux

We can build an x86 library from x64 gcc directly. However, for arm64 we may need a toolchain file.

#### WebAssembly

We must build **static** library targeting wasm. We can best to build using .NET built-in Emscripten.
<https://github.com/dotnet/runtime/issues/61600#issuecomment-969130532> may be helpful. `emsdk` version to use can be found at <https://github.com/dotnet/runtime/blob/main/src/mono/wasm/emscripten-version.txt>

Example: [OpenCvSharp](https://github.com/shimat/opencvsharp/tree/master/nuget).

Use `browser-wasm` architecture-specific folder. Then add a props file with `NativeFileReferences`.

**Notice**: For static library, `DllImport` does not add prefix `lib`. Therefore, library file name should be `Texture2DDecoderNative.a`, without `lib` prefix.

Microsoft docs: 
- <https://docs.microsoft.com/en-us/aspnet/core/blazor/webassembly-native-dependencies#package-native-dependencies-in-a-nuget-package>
- <https://docs.microsoft.com/en-us/dotnet/standard/native-interop/cross-platform>

### Android

Example: [libvlc-nuget](https://github.com/mfkl/libvlc-nuget).

Nuget package should include a directory `build` containing a `xxx.targets` file.
This file need to use `AndroidNativeLibrary`.

- See [From a convention-based working directory](https://docs.microsoft.com/en-us/nuget/create-packages/creating-a-package#from-a-convention-based-working-directory) for directory convention
To run `CMake` targeting Android, you need NDK installed first.

Then we need to call it from command line. See [Android Doc's Configure CMake](https://developer.android.com/studio/projects/configure-cmake#include-other-cmake-projects):
```bash
cmake
-Hpath/to/cmakelists/folder
-Bpath/to/generated/ninja/project/debug/ABI
-DANDROID_ABI=ABI                               // For example, arm64-v8a
-DANDROID_PLATFORM=platform-version-string      // For example, android-16
-DANDROID_NDK=android-sdk/ndk/ndk-version
-DCMAKE_TOOLCHAIN_FILE=android-sdk/ndk/ndk-version/build/cmake/android.toolchain.cmake
-G Ninja
```

Our Android platform version must be at least `17`, or `malloc_usable_size` does not exist. Reference NDK code:
```c++
/**
 * [malloc_usable_size(3)](http://man7.org/linux/man-pages/man3/malloc_usable_size.3.html)
 * returns the actual size of the given heap block.
 *
 * Available since API level 17.
 */

#if __ANDROID_API__ >= 17
size_t malloc_usable_size(const void* __ptr) __INTRODUCED_IN(17);
#endif /* __ANDROID_API__ >= 17 */
```

### Apple

#### `No SDK found at specified location.`

https://docs.microsoft.com/en-us/answers/questions/296951/visual-studio-for-mac-no-sdk-found-at-specified-lo.html