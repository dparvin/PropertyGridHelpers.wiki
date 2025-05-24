# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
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
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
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
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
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
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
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
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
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
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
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
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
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
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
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
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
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
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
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
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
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
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* namespace 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute constructor (1 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource = AutoCompleteSource.None)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (2 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(params string[] values)
```

| parameter | description |
| --- | --- |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (3 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(Type providerType)
```

| parameter | description |
| --- | --- |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (4 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, params string[] values)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (5 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteMode autoCompleteMode, Type providerType)
```

| parameter | description |
| --- | --- |
| autoCompleteMode | The automatic complete mode. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (6 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(AutoCompleteSource autoCompleteSource, 
    ComboBoxStyle dropDownStyle)
```

| parameter | description |
| --- | --- |
| autoCompleteSource | The automatic complete source. |
| dropDownStyle | The drop down style. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (7 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, params string[] values)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| values | The values. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

---

# AutoCompleteSetupAttribute constructor (8 of 11)

Initializes a new instance of the [`AutoCompleteSetupAttribute`](../AutoCompleteSetupAttribute.md) class.

```csharp
public AutoCompleteSetupAttribute(ComboBoxStyle dropDownStyle, Type providerType)
```

| parameter | description |
| --- | --- |
| dropDownStyle | The drop down style. |
| providerType | Type of the provider. |

## See Also

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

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

* class [AutoCompleteSetupAttribute](../AutoCompleteSetupAttribute.md)
* namespace [PropertyGridHelpers.Attributes](../AutoCompleteSetupAttribute.md.md)
* assembly [PropertyGridHelpers](../../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->

