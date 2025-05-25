# AutoCompleteSetupAttribute class

Specifies auto-complete behavior for a string property in a PropertyGrid, providing suggestions based on built-in sources, a custom string list, an enum, or a static provider.

```csharp
[AttributeUsage(AttributeTargets.Property)]
public class AutoCompleteSetupAttribute : Attribute
```

## Public Members

| name | description |
| --- | --- |
| 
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
    (…) | Initializes a new instance of the 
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
     class. (11 constructors) |
| 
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
     { get; } | Gets the mode that controls how suggestions are shown in the UI. |
| 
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
     { get; } | Gets the source of auto-complete suggestions. |
| 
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
     { get; } | Gets the style of the drop-down editor. |
| 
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
     { get; } | Gets the set of custom string values used for auto-complete suggestions. |
| override 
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
    () | Converts to string. |

## Remarks

This attribute is used in conjunction with a custom UITypeEditor (e.g., `AutoCompleteComboBoxEditor`) to configure how suggestions are shown to the user at design-time in a property grid editor. Auto-complete behavior includes:

* **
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
    ** – The source of the suggestions, such as file system, history list, or custom-defined values.
* **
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
    ** – Defines how the suggestions are shown—inline (Append), in a dropdown (Suggest), or both.
* **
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
    ** – Controls whether the editor is editable (DropDown), fixed (DropDownList), or simple.
* **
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
    ** – If 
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
     is `CustomSource`, this holds the actual list of values used for suggestions.

## Examples

Use with built-in file system suggestions:

```csharp
[AutoCompleteSetup(AutoCompleteSource.FileSystem)]
public string FilePath { get; set; }
```

Use with custom string values:

```csharp
[AutoCompleteSetup("Red", "Green", "Blue")]
public string ColorName { get; set; }
```

Use with enum names:

```csharp
[AutoCompleteSetup(typeof(KnownFruits))]
public string FavoriteFruit { get; set; }
```

Use with static string provider:

```csharp
public static class KnownUsers
{
    public static string[] Values => new[] { "Admin", "Editor", "Viewer" };
}

[AutoCompleteSetup(typeof(KnownUsers))]
public string Role { get; set; }
```

## See Also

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

