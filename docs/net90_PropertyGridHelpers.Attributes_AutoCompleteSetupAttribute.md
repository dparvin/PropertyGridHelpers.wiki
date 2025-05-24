# AutoCompleteSetupAttribute class

Specifies auto-complete behavior for a string property in a PropertyGrid, providing suggestions based on built-in sources, a custom string list, an enum, or a static provider.

```csharp
[AttributeUsage(AttributeTargets.Property)]
public class AutoCompleteSetupAttribute : Attribute
```

## Public Members

| name | description |
| --- | --- |
| [AutoCompleteSetupAttribute](AutoCompleteSetupAttribute/AutoCompleteSetupAttribute.md)(…) | Initializes a new instance of the [`AutoCompleteSetupAttribute`](./AutoCompleteSetupAttribute.md) class. (11 constructors) |
| [AutoCompleteMode](AutoCompleteSetupAttribute/AutoCompleteMode.md) { get; } | Gets the mode that controls how suggestions are shown in the UI. |
| [AutoCompleteSource](AutoCompleteSetupAttribute/AutoCompleteSource.md) { get; } | Gets the source of auto-complete suggestions. |
| [DropDownStyle](AutoCompleteSetupAttribute/DropDownStyle.md) { get; } | Gets the style of the drop-down editor. |
| [Values](AutoCompleteSetupAttribute/Values.md) { get; } | Gets the set of custom string values used for auto-complete suggestions. |
| override [ToString](AutoCompleteSetupAttribute/ToString.md)() | Converts to string. |

## Remarks

This attribute is used in conjunction with a custom UITypeEditor (e.g., `AutoCompleteComboBoxEditor`) to configure how suggestions are shown to the user at design-time in a property grid editor. Auto-complete behavior includes:

* **[`AutoCompleteSource`](./AutoCompleteSetupAttribute/AutoCompleteSource.md)** – The source of the suggestions, such as file system, history list, or custom-defined values.
* **[`AutoCompleteMode`](./AutoCompleteSetupAttribute/AutoCompleteMode.md)** – Defines how the suggestions are shown—inline (Append), in a dropdown (Suggest), or both.
* **[`DropDownStyle`](./AutoCompleteSetupAttribute/DropDownStyle.md)** – Controls whether the editor is editable (DropDown), fixed (DropDownList), or simple.
* **[`Values`](./AutoCompleteSetupAttribute/Values.md)** – If [`AutoCompleteSource`](./AutoCompleteSetupAttribute/AutoCompleteSource.md) is `CustomSource`, this holds the actual list of values used for suggestions.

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
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute class

Specifies auto-complete behavior for a string property in a PropertyGrid, providing suggestions based on built-in sources, a custom string list, an enum, or a static provider.

```csharp
[AttributeUsage(AttributeTargets.Property)]
public class AutoCompleteSetupAttribute : Attribute
```

## Public Members

| name | description |
| --- | --- |
| [AutoCompleteSetupAttribute](AutoCompleteSetupAttribute/AutoCompleteSetupAttribute.md)(…) | Initializes a new instance of the [`AutoCompleteSetupAttribute`](./AutoCompleteSetupAttribute.md) class. (11 constructors) |
| [AutoCompleteMode](AutoCompleteSetupAttribute/AutoCompleteMode.md) { get; } | Gets the mode that controls how suggestions are shown in the UI. |
| [AutoCompleteSource](AutoCompleteSetupAttribute/AutoCompleteSource.md) { get; } | Gets the source of auto-complete suggestions. |
| [DropDownStyle](AutoCompleteSetupAttribute/DropDownStyle.md) { get; } | Gets the style of the drop-down editor. |
| [Values](AutoCompleteSetupAttribute/Values.md) { get; } | Gets the set of custom string values used for auto-complete suggestions. |
| override [ToString](AutoCompleteSetupAttribute/ToString.md)() | Converts to string. |

## Remarks

This attribute is used in conjunction with a custom UITypeEditor (e.g., `AutoCompleteComboBoxEditor`) to configure how suggestions are shown to the user at design-time in a property grid editor. Auto-complete behavior includes:

* **[`AutoCompleteSource`](./AutoCompleteSetupAttribute/AutoCompleteSource.md)** – The source of the suggestions, such as file system, history list, or custom-defined values.
* **[`AutoCompleteMode`](./AutoCompleteSetupAttribute/AutoCompleteMode.md)** – Defines how the suggestions are shown—inline (Append), in a dropdown (Suggest), or both.
* **[`DropDownStyle`](./AutoCompleteSetupAttribute/DropDownStyle.md)** – Controls whether the editor is editable (DropDown), fixed (DropDownList), or simple.
* **[`Values`](./AutoCompleteSetupAttribute/Values.md)** – If [`AutoCompleteSource`](./AutoCompleteSetupAttribute/AutoCompleteSource.md) is `CustomSource`, this holds the actual list of values used for suggestions.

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

* namespace [PropertyGridHelpers.Attributes](../PropertyGridHelpers.AttributesNamespace.md.md)
* assembly [PropertyGridHelpers](../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute class

Specifies auto-complete behavior for a string property in a PropertyGrid, providing suggestions based on built-in sources, a custom string list, an enum, or a static provider.

```csharp
[AttributeUsage(AttributeTargets.Property)]
public class AutoCompleteSetupAttribute : Attribute
```

## Public Members

| name | description |
| --- | --- |
| [AutoCompleteSetupAttribute](AutoCompleteSetupAttribute/AutoCompleteSetupAttribute.md)(…) | Initializes a new instance of the [`AutoCompleteSetupAttribute`](./AutoCompleteSetupAttribute.md) class. (11 constructors) |
| [AutoCompleteMode](AutoCompleteSetupAttribute/AutoCompleteMode.md) { get; } | Gets the mode that controls how suggestions are shown in the UI. |
| [AutoCompleteSource](AutoCompleteSetupAttribute/AutoCompleteSource.md) { get; } | Gets the source of auto-complete suggestions. |
| [DropDownStyle](AutoCompleteSetupAttribute/DropDownStyle.md) { get; } | Gets the style of the drop-down editor. |
| [Values](AutoCompleteSetupAttribute/Values.md) { get; } | Gets the set of custom string values used for auto-complete suggestions. |
| override [ToString](AutoCompleteSetupAttribute/ToString.md)() | Converts to string. |

## Remarks

This attribute is used in conjunction with a custom UITypeEditor (e.g., `AutoCompleteComboBoxEditor`) to configure how suggestions are shown to the user at design-time in a property grid editor. Auto-complete behavior includes:

* **[`AutoCompleteSource`](./AutoCompleteSetupAttribute/AutoCompleteSource.md)** – The source of the suggestions, such as file system, history list, or custom-defined values.
* **[`AutoCompleteMode`](./AutoCompleteSetupAttribute/AutoCompleteMode.md)** – Defines how the suggestions are shown—inline (Append), in a dropdown (Suggest), or both.
* **[`DropDownStyle`](./AutoCompleteSetupAttribute/DropDownStyle.md)** – Controls whether the editor is editable (DropDown), fixed (DropDownList), or simple.
* **[`Values`](./AutoCompleteSetupAttribute/Values.md)** – If [`AutoCompleteSource`](./AutoCompleteSetupAttribute/AutoCompleteSource.md) is `CustomSource`, this holds the actual list of values used for suggestions.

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

* namespace [PropertyGridHelpers.Attributes](../PropertyGridHelpers.AttributesNamespace.md.md)
* assembly [PropertyGridHelpers](../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    
* assembly 
        param($match)

        $text = $match.Groups[1].Value
        $up = $match.Groups[2].Value
        $targetFile = $match.Groups[3].Value

        $flattenedSelf = # AutoCompleteSetupAttribute class

Specifies auto-complete behavior for a string property in a PropertyGrid, providing suggestions based on built-in sources, a custom string list, an enum, or a static provider.

```csharp
[AttributeUsage(AttributeTargets.Property)]
public class AutoCompleteSetupAttribute : Attribute
```

## Public Members

| name | description |
| --- | --- |
| [AutoCompleteSetupAttribute](AutoCompleteSetupAttribute/AutoCompleteSetupAttribute.md)(…) | Initializes a new instance of the [`AutoCompleteSetupAttribute`](./AutoCompleteSetupAttribute.md) class. (11 constructors) |
| [AutoCompleteMode](AutoCompleteSetupAttribute/AutoCompleteMode.md) { get; } | Gets the mode that controls how suggestions are shown in the UI. |
| [AutoCompleteSource](AutoCompleteSetupAttribute/AutoCompleteSource.md) { get; } | Gets the source of auto-complete suggestions. |
| [DropDownStyle](AutoCompleteSetupAttribute/DropDownStyle.md) { get; } | Gets the style of the drop-down editor. |
| [Values](AutoCompleteSetupAttribute/Values.md) { get; } | Gets the set of custom string values used for auto-complete suggestions. |
| override [ToString](AutoCompleteSetupAttribute/ToString.md)() | Converts to string. |

## Remarks

This attribute is used in conjunction with a custom UITypeEditor (e.g., `AutoCompleteComboBoxEditor`) to configure how suggestions are shown to the user at design-time in a property grid editor. Auto-complete behavior includes:

* **[`AutoCompleteSource`](./AutoCompleteSetupAttribute/AutoCompleteSource.md)** – The source of the suggestions, such as file system, history list, or custom-defined values.
* **[`AutoCompleteMode`](./AutoCompleteSetupAttribute/AutoCompleteMode.md)** – Defines how the suggestions are shown—inline (Append), in a dropdown (Suggest), or both.
* **[`DropDownStyle`](./AutoCompleteSetupAttribute/DropDownStyle.md)** – Controls whether the editor is editable (DropDown), fixed (DropDownList), or simple.
* **[`Values`](./AutoCompleteSetupAttribute/Values.md)** – If [`AutoCompleteSource`](./AutoCompleteSetupAttribute/AutoCompleteSource.md) is `CustomSource`, this holds the actual list of values used for suggestions.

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

* namespace [PropertyGridHelpers.Attributes](../PropertyGridHelpers.AttributesNamespace.md.md)
* assembly [PropertyGridHelpers](../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name
        $depth = ($up -split '\.\./').Length - 1
        $basePath = ($flattenedSelf -replace '_', '/') -split '/' | Select-Object -First ($flattenedSelf.Length - $depth - 1)
        $newRel = "$($basePath -join '/')/$targetFile" -replace '^/', ''

        if ($pathMap.ContainsKey($newRel)) {
            return "[$text]($($pathMap[$newRel]))"
        } else {
            Write-Warning "Unresolved link: $match.Value in $(# AutoCompleteSetupAttribute class

Specifies auto-complete behavior for a string property in a PropertyGrid, providing suggestions based on built-in sources, a custom string list, an enum, or a static provider.

```csharp
[AttributeUsage(AttributeTargets.Property)]
public class AutoCompleteSetupAttribute : Attribute
```

## Public Members

| name | description |
| --- | --- |
| [AutoCompleteSetupAttribute](AutoCompleteSetupAttribute/AutoCompleteSetupAttribute.md)(…) | Initializes a new instance of the [`AutoCompleteSetupAttribute`](./AutoCompleteSetupAttribute.md) class. (11 constructors) |
| [AutoCompleteMode](AutoCompleteSetupAttribute/AutoCompleteMode.md) { get; } | Gets the mode that controls how suggestions are shown in the UI. |
| [AutoCompleteSource](AutoCompleteSetupAttribute/AutoCompleteSource.md) { get; } | Gets the source of auto-complete suggestions. |
| [DropDownStyle](AutoCompleteSetupAttribute/DropDownStyle.md) { get; } | Gets the style of the drop-down editor. |
| [Values](AutoCompleteSetupAttribute/Values.md) { get; } | Gets the set of custom string values used for auto-complete suggestions. |
| override [ToString](AutoCompleteSetupAttribute/ToString.md)() | Converts to string. |

## Remarks

This attribute is used in conjunction with a custom UITypeEditor (e.g., `AutoCompleteComboBoxEditor`) to configure how suggestions are shown to the user at design-time in a property grid editor. Auto-complete behavior includes:

* **[`AutoCompleteSource`](./AutoCompleteSetupAttribute/AutoCompleteSource.md)** – The source of the suggestions, such as file system, history list, or custom-defined values.
* **[`AutoCompleteMode`](./AutoCompleteSetupAttribute/AutoCompleteMode.md)** – Defines how the suggestions are shown—inline (Append), in a dropdown (Suggest), or both.
* **[`DropDownStyle`](./AutoCompleteSetupAttribute/DropDownStyle.md)** – Controls whether the editor is editable (DropDown), fixed (DropDownList), or simple.
* **[`Values`](./AutoCompleteSetupAttribute/Values.md)** – If [`AutoCompleteSource`](./AutoCompleteSetupAttribute/AutoCompleteSource.md) is `CustomSource`, this holds the actual list of values used for suggestions.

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

* namespace [PropertyGridHelpers.Attributes](../PropertyGridHelpers.AttributesNamespace.md.md)
* assembly [PropertyGridHelpers](../PropertyGridHelpers.md)

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->
.Name)"
            return $match.Value
        }
    

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->

