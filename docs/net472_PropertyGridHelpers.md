# PropertyGridHelpers assembly

## PropertyGridHelpers.Attributes namespace

| public type | description |
| --- | --- |
| class [AllowBlankAttribute](net472_PropertyGridHelpers.Attributes_AllowBlankAttribute.md) | Specifies whether a blank (empty) value is allowed for a property, typically used in dropdown editors. |
| class [AutoCompleteSetupAttribute](./PropertyGridHelpers.Attributes/AutoCompleteSetupAttribute.md) | Specifies auto-complete behavior for a string property in a PropertyGrid, providing suggestions based on built-in sources, a custom string list, an enum, or a static provider. |
| class [DynamicPathSourceAttribute](./PropertyGridHelpers.Attributes/DynamicPathSourceAttribute.md) | Specifies that another property dynamically provides the path to the resources used to display this property in the PropertyGrid. |
| class [EnumImageAttribute](./PropertyGridHelpers.Attributes/EnumImageAttribute.md) | Associates an image with an Enum field for display in a property grid. |
| class [EnumTextAttribute](./PropertyGridHelpers.Attributes/EnumTextAttribute.md) | Specifies a user-friendly text representation for an Enum field, primarily for display in a property grid or UI elements. |
| class [FileExtensionAttribute](./PropertyGridHelpers.Attributes/FileExtensionAttribute.md) | File Extension Attribute for modifying the way that resources are loaded into the [`ImageTextUIEditor`](./PropertyGridHelpers.UIEditors/ImageTextUIEditor.md) class. |
| class [LocalizedCategoryAttribute](./PropertyGridHelpers.Attributes/LocalizedCategoryAttribute.md) | Attribute for specifying a localized category name for a property or event. |
| class [LocalizedDescriptionAttribute](./PropertyGridHelpers.Attributes/LocalizedDescriptionAttribute.md) | Specifies a localized description for a property, event, or other member in a class. |
| class [LocalizedDisplayNameAttribute](./PropertyGridHelpers.Attributes/LocalizedDisplayNameAttribute.md) | Specifies a localized display name for a property, event, or other member in a class. |
| class [LocalizedEnumTextAttribute](./PropertyGridHelpers.Attributes/LocalizedEnumTextAttribute.md) | Specifies a localized text representation for an Enum field, retrieving the display text from a resource file. |
| abstract class [LocalizedTextAttribute](./PropertyGridHelpers.Attributes/LocalizedTextAttribute.md) | Base class for localized text attributes. |
| class [ResourcePathAttribute](./PropertyGridHelpers.Attributes/ResourcePathAttribute.md) | Specifies a resource path for use with the [`ImageTextUIEditor`](./PropertyGridHelpers.UIEditors/ImageTextUIEditor.md) class. |

## PropertyGridHelpers.Controls namespace

| public type | description |
| --- | --- |
| class [AutoCompleteComboBox](./PropertyGridHelpers.Controls/AutoCompleteComboBox.md) | A specialized ComboBox designed for use in a PropertyGrid drop-down editor, supporting auto-completion and value commitment handling. |
| class [FlagCheckedListBox](./PropertyGridHelpers.Controls/FlagCheckedListBox.md) | A custom CheckedListBox control designed for editing properties backed by [Flags] enumerations. It presents each enum value as a checkbox, allowing users to select multiple values that combine into a composite flag. This control is typically hosted in a drop-down editor (e.g., UITypeEditor) using [`DropDownVisualizer`](./PropertyGridHelpers.UIEditors/DropDownVisualizer-1.md) to support property editing within a PropertyGrid. |
| class [FlagCheckedListBoxItem](./PropertyGridHelpers.Controls/FlagCheckedListBoxItem.md) | Represents an item in the CheckListBox |

## PropertyGridHelpers.Converters namespace

| public type | description |
| --- | --- |
| class [EnumTextConverter&lt;T&gt;](./PropertyGridHelpers.Converters/EnumTextConverter-1.md) | Generic version of Enum Text Converter |
| class [EnumTextConverter](./PropertyGridHelpers.Converters/EnumTextConverter.md) | Enum Text Converter |
| class [OnlySelectableTypeConverter](./PropertyGridHelpers.Converters/OnlySelectableTypeConverter.md) | Provides a type converter that restricts input to selectable values only. |
| class [TypeConverter&lt;T&gt;](./PropertyGridHelpers.Converters/TypeConverter-1.md) | Convert a type to another type. Used for expandable objects. |

## PropertyGridHelpers.Enums namespace

| public type | description |
| --- | --- |
| enum [ImageLocation](./PropertyGridHelpers.Enums/ImageLocation.md) | Select the location to look for the image to display |

## PropertyGridHelpers.PropertyDescriptors namespace

| public type | description |
| --- | --- |
| class [LocalizedPropertyDescriptor](./PropertyGridHelpers.PropertyDescriptors/LocalizedPropertyDescriptor.md) | Localized Property Descriptor |

## PropertyGridHelpers.ServiceProviders namespace

| public type | description |
| --- | --- |
| class [CustomServiceProvider](./PropertyGridHelpers.ServiceProviders/CustomServiceProvider.md) | Custom Service Provider |

## PropertyGridHelpers.Support namespace

| public type | description |
| --- | --- |
| interface [IDropDownEditorControl](./PropertyGridHelpers.Support/IDropDownEditorControl.md) | Interface for a control that can be used to edit a value in a drop-down editor. |
| static class [Support](./PropertyGridHelpers.Support/Support.md) | Functions used to Support the processes provided by the PropertyGridHelpers library. |

## PropertyGridHelpers.TypeDescriptionProviders namespace

| public type | description |
| --- | --- |
| class [LocalizedTypeDescriptionProvider](./PropertyGridHelpers.TypeDescriptionProviders/LocalizedTypeDescriptionProvider.md) | Localized Type Description Provider |

## PropertyGridHelpers.TypeDescriptors namespace

| public type | description |
| --- | --- |
| class [CustomTypeDescriptorContext](./PropertyGridHelpers.TypeDescriptors/CustomTypeDescriptorContext.md) | Custom Type Descriptor Context |
| class [LocalizedTypeDescriptor](./PropertyGridHelpers.TypeDescriptors/LocalizedTypeDescriptor.md) | Type Descriptor used to localize property names, categories and descriptions. |

## PropertyGridHelpers.UIEditors namespace

| public type | description |
| --- | --- |
| class [AutoCompleteComboBoxEditor](./PropertyGridHelpers.UIEditors/AutoCompleteComboBoxEditor.md) | Provides a UITypeEditor that displays an [`AutoCompleteComboBox`](./PropertyGridHelpers.Controls/AutoCompleteComboBox.md) in a drop-down editor within the PropertyGrid. |
| class [CollectionUIEditor&lt;T&gt;](./PropertyGridHelpers.UIEditors/CollectionUIEditor-1.md) | Generic class for dealing with a list of items of a specific type |
| class [DropDownVisualizer&lt;TControl&gt;](./PropertyGridHelpers.UIEditors/DropDownVisualizer-1.md) | A reusable drop-down UITypeEditor that hosts a custom Windows Forms control to edit a property value. |
| class [FlagEnumUIEditor&lt;T&gt;](./PropertyGridHelpers.UIEditors/FlagEnumUIEditor-1.md) | A generic UITypeEditor for editing flag-style enums in a PropertyGrid, with support for customized display text using a specified EnumConverter. |
| class [FlagEnumUIEditor](./PropertyGridHelpers.UIEditors/FlagEnumUIEditor.md) | A reusable UITypeEditor for editing [Flags]-decorated enums in a PropertyGrid using a drop-down checklist. |
| class [ImageTextUIEditor&lt;T&gt;](./PropertyGridHelpers.UIEditors/ImageTextUIEditor-1.md) | A generic UITypeEditor that displays an enumeration with both images and localized text in a drop-down list. |
| class [ImageTextUIEditor](./PropertyGridHelpers.UIEditors/ImageTextUIEditor.md) | Provides a UITypeEditor for editing enumeration values that have associated images. |
| class [ResourcePathEditor](./PropertyGridHelpers.UIEditors/ResourcePathEditor.md) | Provides a UITypeEditor that enables selection of embedded resource paths from a dropdown list in the PropertyGrid. |

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->

