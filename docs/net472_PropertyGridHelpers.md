# PropertyGridHelpers assembly

## Summary
Provides components, attributes, and infrastructure for extending and customizing property grid behavior in .NET applications.

## Remarks
The PropertyGridHelpers namespace is primarily intended for use in internal tools, developer utilities, and custom control development where enhanced property editing and metadata-driven configuration are needed.

While not commonly used in customer-facing applications, the .NET PropertyGrid control remains a powerful tool for design-time experiences and administrative interfaces. This library makes it easier to add localization, custom editors, dynamic value sources, and fine-grained control over property presentation.

| Namespace Name | description |
| --- | --- |
| [PropertyGridHelpers.Attributes](net472_PropertyGridHelpers.AttributesNamespace) | Provides attributes that extend the functionality of property grids in the user's project. |
| [PropertyGridHelpers.Controls](net472_PropertyGridHelpers.ControlsNamespace) | The PropertyGridHelpers.Controls namespace contains controls used in the property grid. |
| [PropertyGridHelpers.Converters](net472_PropertyGridHelpers.ConvertersNamespace) | The PropertyGridHelpers.Converters namespace contains type converters used in displaying data in the property grid. |
| [PropertyGridHelpers.Enums](net472_PropertyGridHelpers.EnumsNamespace) | The PropertyGridHelpers.Enums namespace contains enumerations used in converters, Attributes and UIEditors in the PropertyGridHelpers component. |
| [PropertyGridHelpers.PropertyDescriptors](net472_PropertyGridHelpers.PropertyDescriptorsNamespace) | Provides objects to describe the meta data for a property |
| [PropertyGridHelpers.ServiceProviders](net472_PropertyGridHelpers.ServiceProvidersNamespace) | The PropertyGridHelpers.ServiceProviders namespace provides infrastructure for working with  in scenarios where lightweight or ad-hoc service resolution is needed. It includes the CustomServiceProvider, a simple implementation of  that can be used to manually register and resolve services without relying on a full dependency injection framework.

This is useful for unit testing or for using core functionality from the PropertyGridHelpers library without relying on attributes or requiring integration with a visual property grid control. |
| [PropertyGridHelpers.Support](net472_PropertyGridHelpers.SupportNamespace) | The PropertyGridHelpers.Support namespace contains classes that support processes provided by PropertyGridHelpers. |
| [PropertyGridHelpers.TypeDescriptionProviders](net472_PropertyGridHelpers.TypeDescriptionProvidersNamespace) | Provides objects to describe the meta data for all the properties in the class where it is applied. |
| [PropertyGridHelpers.TypeDescriptors](net472_PropertyGridHelpers.TypeDescriptorsNamespace) | The PropertyGridHelpers.TypeDescriptors namespace contains type descriptors that can be used to help call routines in the Support namespace |
| [PropertyGridHelpers.UIEditors](net472_PropertyGridHelpers.UIEditorsNamespace) | The PropertyGridHelpers.UIEditors namespace contains UI editors that provide a lot of helpful functionality for the property grid. |


