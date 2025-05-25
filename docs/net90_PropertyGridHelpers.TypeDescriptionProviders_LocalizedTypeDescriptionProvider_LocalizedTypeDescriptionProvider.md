# LocalizedTypeDescriptionProvider constructor (1 of 2)

Initializes a new instance of the 
        param($match)

        $text = $match.Groups[1].Value
        $originalLink = $match.Groups[2].Value -replace '\\', '/'
        $normalizedPath = $originalLink.TrimStart('./')

        if ($pathMap.ContainsKey($normalizedPath)) {
            $flattenedName = $pathMap[$normalizedPath]
            $flattenedNameNoExt = [System.IO.Path]::GetFileNameWithoutExtension($flattenedName)
            return "[$text]($flattenedNameNoExt)"
        } else {
            Write-Warning "Unresolved link: $originalLink in $file"
            return $match.Value
        }
     class.

```csharp
public LocalizedTypeDescriptionProvider()
```

## See Also

* class 
        param($match)

        $text = $match.Groups[1].Value
        $originalLink = $match.Groups[2].Value -replace '\\', '/'
        $normalizedPath = $originalLink.TrimStart('./')

        if ($pathMap.ContainsKey($normalizedPath)) {
            $flattenedName = $pathMap[$normalizedPath]
            $flattenedNameNoExt = [System.IO.Path]::GetFileNameWithoutExtension($flattenedName)
            return "[$text]($flattenedNameNoExt)"
        } else {
            Write-Warning "Unresolved link: $originalLink in $file"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $originalLink = $match.Groups[2].Value -replace '\\', '/'
        $normalizedPath = $originalLink.TrimStart('./')

        if ($pathMap.ContainsKey($normalizedPath)) {
            $flattenedName = $pathMap[$normalizedPath]
            $flattenedNameNoExt = [System.IO.Path]::GetFileNameWithoutExtension($flattenedName)
            return "[$text]($flattenedNameNoExt)"
        } else {
            Write-Warning "Unresolved link: $originalLink in $file"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $originalLink = $match.Groups[2].Value -replace '\\', '/'
        $normalizedPath = $originalLink.TrimStart('./')

        if ($pathMap.ContainsKey($normalizedPath)) {
            $flattenedName = $pathMap[$normalizedPath]
            $flattenedNameNoExt = [System.IO.Path]::GetFileNameWithoutExtension($flattenedName)
            return "[$text]($flattenedNameNoExt)"
        } else {
            Write-Warning "Unresolved link: $originalLink in $file"
            return $match.Value
        }
    

---

# LocalizedTypeDescriptionProvider constructor (2 of 2)

Localized Type Description Provider

```csharp
public LocalizedTypeDescriptionProvider(Type type)
```

| parameter | description |
| --- | --- |
| type | The type. |

## Remarks

Initializes a new instance of the 
        param($match)

        $text = $match.Groups[1].Value
        $originalLink = $match.Groups[2].Value -replace '\\', '/'
        $normalizedPath = $originalLink.TrimStart('./')

        if ($pathMap.ContainsKey($normalizedPath)) {
            $flattenedName = $pathMap[$normalizedPath]
            $flattenedNameNoExt = [System.IO.Path]::GetFileNameWithoutExtension($flattenedName)
            return "[$text]($flattenedNameNoExt)"
        } else {
            Write-Warning "Unresolved link: $originalLink in $file"
            return $match.Value
        }
     class.

## Examples

```csharp
[ResourcePath(nameof(TestControl))]
[TypeDescriptionProvider(typeof(LocalizedTypeDescriptionProvider))]
public partial class TestControl : UserControl
{
    [LocalizedCategory("Category_Layout")]
    [LocalizedDescription("Description_Scrollbar")]
    [LocalizedDisplayName("DisplayName_Scrollbar")]
    [Editor(typeof(FlagEnumUIEditor<EnumTextConverter<ScrollBars>>), typeof(UITypeEditor))]
    [TypeConverter(typeof(EnumTextConverter<ScrollBars>))]
    [DefaultValue(ScrollBars.None)]
    [DesignerSerializationVisibility(DesignerSerializationVisibility.Visible)]
    [EditorBrowsable(EditorBrowsableState.Always)]
    [Bindable(true)]
    public ScrollBars Scrollbars
    {
        get => _Scrollbars;
        set => _Scrollbars = value;
    }
}
```

## See Also

* class 
        param($match)

        $text = $match.Groups[1].Value
        $originalLink = $match.Groups[2].Value -replace '\\', '/'
        $normalizedPath = $originalLink.TrimStart('./')

        if ($pathMap.ContainsKey($normalizedPath)) {
            $flattenedName = $pathMap[$normalizedPath]
            $flattenedNameNoExt = [System.IO.Path]::GetFileNameWithoutExtension($flattenedName)
            return "[$text]($flattenedNameNoExt)"
        } else {
            Write-Warning "Unresolved link: $originalLink in $file"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $originalLink = $match.Groups[2].Value -replace '\\', '/'
        $normalizedPath = $originalLink.TrimStart('./')

        if ($pathMap.ContainsKey($normalizedPath)) {
            $flattenedName = $pathMap[$normalizedPath]
            $flattenedNameNoExt = [System.IO.Path]::GetFileNameWithoutExtension($flattenedName)
            return "[$text]($flattenedNameNoExt)"
        } else {
            Write-Warning "Unresolved link: $originalLink in $file"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $originalLink = $match.Groups[2].Value -replace '\\', '/'
        $normalizedPath = $originalLink.TrimStart('./')

        if ($pathMap.ContainsKey($normalizedPath)) {
            $flattenedName = $pathMap[$normalizedPath]
            $flattenedNameNoExt = [System.IO.Path]::GetFileNameWithoutExtension($flattenedName)
            return "[$text]($flattenedNameNoExt)"
        } else {
            Write-Warning "Unresolved link: $originalLink in $file"
            return $match.Value
        }
    

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->

