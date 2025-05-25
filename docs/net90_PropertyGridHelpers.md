# PropertyGridHelpers assembly

## PropertyGridHelpers.Attributes namespace

| public type | description |
| --- | --- |
| classÂ [AllowBlankAttribute](net90_PropertyGridHelpers.Attributes_AllowBlankAttribute) | Specifies whether a blank (empty) value is allowed for a property, typically used in dropdown editors. |
| classÂ [AutoCompleteSetupAttribute](net90_PropertyGridHelpers.Attributes_AutoCompleteSetupAttribute) | Specifies auto-complete behavior for a string property in a PropertyGrid, providing suggestions based on built-in sources, a custom string list, an enum, or a static provider. |
| classÂ [DynamicPathSourceAttribute](net90_PropertyGridHelpers.Attributes_DynamicPathSourceAttribute) | Specifies that another property dynamically provides the path to the resources used to display this property in the PropertyGrid. |
| classÂ [EnumImageAttribute](net90_PropertyGridHelpers.Attributes_EnumImageAttribute) | Associates an image with an Enum field for display in a property grid. |
| classÂ [EnumTextAttribute](net90_PropertyGridHelpers.Attributes_EnumTextAttribute) | Specifies a user-friendly text representation for an Enum field, primarily for display in a property grid or UI elements. |
| classÂ [FileExtensionAttribute](net90_PropertyGridHelpers.Attributes_FileExtensionAttribute) | File Extension Attribute for modifying the way that resources are loaded into the [`ImageTextUIEditor`](net90_PropertyGridHelpers.UIEditors_ImageTextUIEditor) class. |
| classÂ [LocalizedCategoryAttribute](net90_PropertyGridHelpers.Attributes_LocalizedCategoryAttribute) | Attribute for specifying a localized category name for a property or event. |
| classÂ [LocalizedDescriptionAttribute](net90_PropertyGridHelpers.Attributes_LocalizedDescriptionAttribute) | Specifies a localized description for a property, event, or other member in a class. |
| classÂ [LocalizedDisplayNameAttribute](net90_PropertyGridHelpers.Attributes_LocalizedDisplayNameAttribute) | Specifies a localized display name for a property, event, or other member in a class. |
| classÂ [LocalizedEnumTextAttribute](net90_PropertyGridHelpers.Attributes_LocalizedEnumTextAttribute) | Specifies a localized text representation for an Enum field, retrieving the display text from a resource file. |
| abstractÂ classÂ [LocalizedTextAttribute](net90_PropertyGridHelpers.Attributes_LocalizedTextAttribute) | Base class for localized text attributes. |
| classÂ [ResourcePathAttribute](net90_PropertyGridHelpers.Attributes_ResourcePathAttribute) | Specifies a resource path for use with the [`ImageTextUIEditor`](net90_PropertyGridHelpers.UIEditors_ImageTextUIEditor) class. |

## PropertyGridHelpers.Controls namespace

| public type | description |
| --- | --- |
| classÂ [AutoCompleteComboBox](net90_PropertyGridHelpers.Controls_AutoCompleteComboBox) | A specialized ComboBox designed for use in a PropertyGrid drop-down editor, supporting auto-completion and value commitment handling. |
| classÂ [FlagCheckedListBox](net90_PropertyGridHelpers.Controls_FlagCheckedListBox) | A custom CheckedListBox control designed for editing properties backed by [Flags] enumerations. It presents each enum value as a checkbox, allowing users to select multiple values that combine into a composite flag. This control is typically hosted in a drop-down editor (e.g., UITypeEditor) using [`DropDownVisualizer`](net90_PropertyGridHelpers.UIEditors_DropDownVisualizer-1) to support property editing within a PropertyGrid. |
| classÂ [FlagCheckedListBoxItem](net90_PropertyGridHelpers.Controls_FlagCheckedListBoxItem) | Represents an item in the CheckListBox |

## PropertyGridHelpers.Converters namespace

| public type | description |
| --- | --- |
| classÂ [EnumTextConverter&lt;T&gt;](net90_PropertyGridHelpers.Converters_EnumTextConverter-1) | Generic version of Enum Text Converter |
| classÂ [EnumTextConverter](net90_PropertyGridHelpers.Converters_EnumTextConverter) | Enum Text Converter |
| classÂ [OnlySelectableTypeConverter](net90_PropertyGridHelpers.Converters_OnlySelectableTypeConverter) | Provides a type converter that restricts input to selectable values only. |
| classÂ [TypeConverter&lt;T&gt;](net90_PropertyGridHelpers.Converters_TypeConverter-1) | Convert a type to another type. Used for expandable objects. |

## PropertyGridHelpers.Enums namespace

| public type | description |
| --- | --- |
| enumÂ [ImageLocation](net90_PropertyGridHelpers.Enums_ImageLocation) | Select the location to look for the image to display |

## PropertyGridHelpers.PropertyDescriptors namespace

| public type | description |
| --- | --- |
| classÂ [LocalizedPropertyDescriptor](net90_PropertyGridHelpers.PropertyDescriptors_LocalizedPropertyDescriptor) | Localized Property Descriptor |

## PropertyGridHelpers.ServiceProviders namespace

| public type | description |
| --- | --- |
| classÂ [CustomServiceProvider](net90_PropertyGridHelpers.ServiceProviders_CustomServiceProvider) | Custom Service Provider |

## PropertyGridHelpers.Support namespace

| public type | description |
| --- | --- |
| interfaceÂ [IDropDownEditorControl](net90_PropertyGridHelpers.Support_IDropDownEditorControl) | Interface for a control that can be used to edit a value in a drop-down editor. |
| staticÂ classÂ [Support](net90_PropertyGridHelpers.Support_Support) | Functions used to Support the processes provided by the PropertyGridHelpers library. |

## PropertyGridHelpers.TypeDescriptionProviders namespace

| public type | description |
| --- | --- |
| classÂ [LocalizedTypeDescriptionProvider](net90_PropertyGridHelpers.TypeDescriptionProviders_LocalizedTypeDescriptionProvider) | Localized Type Description Provider |

## PropertyGridHelpers.TypeDescriptors namespace

| public type | description |
| --- | --- |
| classÂ [CustomTypeDescriptorContext](net90_PropertyGridHelpers.TypeDescriptors_CustomTypeDescriptorContext) | Custom Type Descriptor Context |
| classÂ [LocalizedTypeDescriptor](net90_PropertyGridHelpers.TypeDescriptors_LocalizedTypeDescriptor) | Type Descriptor used to localize property names, categories and descriptions. |

## PropertyGridHelpers.UIEditors namespace

| public type | description |
| --- | --- |
| classÂ [AutoCompleteComboBoxEditor](net90_PropertyGridHelpers.UIEditors_AutoCompleteComboBoxEditor) | Provides a UITypeEditor that displays an [`AutoCompleteComboBox`](net90_PropertyGridHelpers.Controls_AutoCompleteComboBox) in a drop-down editor within the PropertyGrid. |
| classÂ [CollectionUIEditor&lt;T&gt;](net90_PropertyGridHelpers.UIEditors_CollectionUIEditor-1) | Generic class for dealing with a list of items of a specific type |
| classÂ [DropDownVisualizer&lt;TControl&gt;](net90_PropertyGridHelpers.UIEditors_DropDownVisualizer-1) | A reusable drop-down UITypeEditor that hosts a custom Windows Forms control to edit a property value. |
| classÂ [FlagEnumUIEditor&lt;T&gt;](net90_PropertyGridHelpers.UIEditors_FlagEnumUIEditor-1) | A generic UITypeEditor for editing flag-style enums in a PropertyGrid, with support for customized display text using a specified EnumConverter. |
| classÂ [FlagEnumUIEditor](net90_PropertyGridHelpers.UIEditors_FlagEnumUIEditor) | A reusable UITypeEditor for editing [Flags]-decorated enums in a PropertyGrid using a drop-down checklist. |
| classÂ [ImageTextUIEditor&lt;T&gt;](net90_PropertyGridHelpers.UIEditors_ImageTextUIEditor-1) | A generic UITypeEditor that displays an enumeration with both images and localized text in a drop-down list. |
| classÂ [ImageTextUIEditor](net90_PropertyGridHelpers.UIEditors_ImageTextUIEditor) | Provides a UITypeEditor for editing enumeration values that have associated images. |
| classÂ [ResourcePathEditor](net90_PropertyGridHelpers.UIEditors_ResourcePathEditor) | Provides a UITypeEditor that enables selection of embedded resource paths from a dropdown list in the PropertyGrid. |

<!-- DO NOT EDIT: generated by xmldocmd for PropertyGridHelpers.dll -->


