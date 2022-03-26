## GUI build issues

### Error `MSB3822`

> 非字串資源在執行階段需要 System.Resources.Extensions 組件，但在這個專案的參考中找不到它。 \
> Non-string resources require the System.Resources.Extensions assembly at runtime, but it was not found in this project's references.

See <https://github.com/dotnet/msbuild/issues/5787>, adding reference to `System.Resources.Extensions` fixed it.
```patch
<ItemGroup>
+   <PackageReference Include="System.Resources.Extensions" Version="6.0.0" />
</ItemGroup>
```

### Error `MSB3823`

> 非字串資源需要屬性 GenerateResourceUsePreserializedResources 設定為 true。 \
> Non-string resources require the property GenerateResourceUsePreserializedResources to be set to true

See <https://github.com/dotnet/msbuild/issues/4704>, adding `GenerateResourceUsePreserializedResources=true` property fixes it.
```patch
<PropertyGroup>
+   <GenerateResourceUsePreserializedResources>true</GenerateResourceUsePreserializedResources>
</PropertyGroup>
```

### Move DLLs to .NET native path

```patch
 <ContentWithTargetPath Include="Libraries\x86\fmod.dll">
     <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
-    <TargetPath>x64\fmod.dll</TargetPath>
+    <TargetPath>runtimes\win-x86\native\fmod.dll</TargetPath>
 </ContentWithTargetPath>
 <ContentWithTargetPath Include="Libraries\x64\fmod.dll">
     <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
-    <TargetPath>x86\fmod.dll</TargetPath>
+    <TargetPath>runtimes\win-x64\native\fmod.dll</TargetPath>
 </ContentWithTargetPath>
```

## Reference package releated issues

### `SixLabors.ImageSharp.Drawing` 1.0.0-beta14

The method `TryGetSinglePixelSpan` is now replaced with `DangerousTryGetSinglePixelMemory`.  See [Pixel processing breaking changes & API discussion #1739
](https://github.com/SixLabors/ImageSharp/issues/1739)

```patch
public class Image<TPixel>
{
-   public bool TryGetSinglePixelSpan(out Span<TPixel> span)
+   public bool DangerousTryGetSinglePixelMemory(out Memory<TPixel> memory);
}
```

AssetStudio uses this function for converting `Image<TPixel>` to `byte[]`.

```csharp
public static byte[] ConvertToBytes<TPixel>(this Image<TPixel> image) where TPixel : unmanaged, IPixel<TPixel>
{
    if (image.TryGetSinglePixelSpan(out var pixelSpan))
    {
        return MemoryMarshal.AsBytes(pixelSpan).ToArray();
    }
    return null;
}
```

A quick fix is, to use `.Span` to change it to span:
```patch
public static byte[] ConvertToBytes<TPixel>(this Image<TPixel> image) where TPixel : unmanaged, IPixel<TPixel>
{
-   if (image.TryGetSinglePixelSpan(out var pixelSpan))
+   if (image.DangerousTryGetSinglePixelMemory(out var memory))
    {
-       return MemoryMarshal.AsBytes(pixelSpan).ToArray();
+       return MemoryMarshal.AsBytes(memory.span).ToArray();
    }
    return null;
}
```

But I believe if we use `MemoryHandle`, there is better way to do it.