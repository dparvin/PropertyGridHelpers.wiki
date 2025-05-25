# AutoCompleteSetupAttribute constructor (1 of 11)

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
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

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

# AutoCompleteSetupAttribute constructor (2 of 11)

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
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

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

# AutoCompleteSetupAttribute constructor (3 of 11)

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
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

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

# AutoCompleteSetupAttribute constructor (4 of 11)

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
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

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

# AutoCompleteSetupAttribute constructor (5 of 11)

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
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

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

# AutoCompleteSetupAttribute constructor (6 of 11)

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
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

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

# AutoCompleteSetupAttribute constructor (7 of 11)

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
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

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

# AutoCompleteSetupAttribute constructor (8 of 11)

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
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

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

# AutoCompleteSetupAttribute constructor (9 of 11)

Initializes a new instance using a predefined source and mode.

```csharp
public AutoCompleteSetupAttribute(
    AutoCompleteMode autoCompleteMode = AutoCompleteMode.SuggestAppend, 
    AutoCompleteSource autoCompleteSource = AutoCompleteSource.None, 
    ComboBoxStyle dropDownStyle = ComboBoxStyle.DropDown)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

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

# AutoCompleteSetupAttribute constructor (10 of 11)

Initializes a new instance using a list of values and an optional mode.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, ComboBoxStyle dropDownStyle, 
    params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| dropDownStyle | The drop down style. |
| values | The values. |

## Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | At least one auto-complete value must be provided. |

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

# AutoCompleteSetupAttribute constructor (11 of 11)

Initializes a new instance using a type provider.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, ComboBoxStyle dropDownStyle, 
    Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The mode. |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | providerType |
| ArgumentException | The type '{providerType.FullName}' must define a public static property named '{requiredPropertyName}'. or The '{requiredPropertyName}' property on '{providerType.FullName}' must be of type string[]. |
| ArgumentNullException | providerType |
| ArgumentException | The type '{providerType.FullName}' must define a public static property named 'Values'. or The 'Values' property on '{providerType.FullName}' must be of type string[]. |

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

