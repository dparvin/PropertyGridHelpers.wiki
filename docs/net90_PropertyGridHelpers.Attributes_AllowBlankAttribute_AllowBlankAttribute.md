# AllowBlankAttribute constructor

Specifies whether a blank (empty) value is allowed for a property, typically used in dropdown editors.

```csharp
public AllowBlankAttribute(bool allow = true, bool includeItem = false, string resourceItem = "")
```

| parameter | description |
| --- | --- |
| allow | if set to `true` allow blank values in the property. |
| includeItem | if set to `true` include item in the dropdown to indicate blank. |
| resourceItem | The resource item to use for displaying the blank item (Leaves it empty when this is not provided). |

## Remarks

This attribute is used in conjunction with editors like 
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
     and converters like 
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
     to optionally include a blank entry in the list of selectable values.

## Examples

```csharp
[AllowBlank(includeItem: true, resourceItem: "Blank_DisplayText")]
[Editor(typeof(ResourcePathEditor), typeof(UITypeEditor))]
[TypeConverter(typeof(OnlySelectableTypeConverter))]
public string ResourcePath { get; set; }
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

