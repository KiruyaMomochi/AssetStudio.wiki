Overview: [Use C/C++ libraries with Xamarin](https://docs.microsoft.com/en-us/xamarin/cross-platform/cpp/)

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

- [Building a Universal macOS Binary - Apple Developer](https://developer.apple.com/documentation/apple-silicon/building-a-universal-macos-binary)

#### `No SDK found at specified location.`

https://docs.microsoft.com/en-us/answers/questions/296951/visual-studio-for-mac-no-sdk-found-at-specified-lo.html