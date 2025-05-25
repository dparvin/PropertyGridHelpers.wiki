# Support.GetFileExtension method

Retrieves the file extension associated with a property, if specified.

```csharp
public static string GetFileExtension(ITypeDescriptorContext context)
```

| parameter | description |
| --- | --- |
| context | The type descriptor context, which provides metadata about the property and its container. |

## Return Value

A string containing the file extension for the resource. If no valid extension is found, returns an empty string.

## Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | Thrown if the referenced property is not found or is not public. |

## Remarks

This method determines the file extension based on the following order of precedence:

1. Checks if the property has a 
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
     and retrieves the value of the property it references.
2. If the referenced property is a string, its value is returned.
3. If the referenced property is an enumeration:

  * Returns the enum's string representation, unless it is `None`, in which case an empty string is returned.
  * If the enum field has an 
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
    , returns its custom text value.
  * If the enum field has a 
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
    , returns its localized text value.

1. If no matching attributes are found, the method returns an empty string.

Normally a user would not call this method directly, but it is used by the UIEditors to load values into the PropertyGrid.

## Examples

Example usage:

```csharp
[FileExtension(nameof(FileType))]
public string FileName { get; set; } = "example";

public string FileType { get; set; } = "xml";

var PropertyDescriptor = TypeDescriptor.GetProperties(this)[nameof(FileName)];
var context = new CustomTypeDescriptorContext(PropertyDescriptor, this);

string extension = GetFileExtension(context);
Console.WriteLine(extension); // Outputs: "xml"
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

