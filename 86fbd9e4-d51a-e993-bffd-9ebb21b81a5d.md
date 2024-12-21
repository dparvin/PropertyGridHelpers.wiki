# EnumTextConverter&lt;T&gt; Class


Generic version of Enum Text Converter



## Definition
**Namespace:** <a href="47340f83-a85e-140f-1a32-2c7426b456f5">PropertyGridHelpers.Converters</a>  
**Assembly:** PropertyGridHelpers (in PropertyGridHelpers.dll) Version: 1.0.0+a681a072c5ae61baab02aed909d1baa35f16ae17

**C#**
``` C#
public class EnumTextConverter<T> : EnumTextConverter
where T : Enum

```
**VB**
``` VB
Public Class EnumTextConverter(Of T As Enum)
	Inherits EnumTextConverter
```
**C++**
``` C++
generic<typename T>
where T : Enum
public ref class EnumTextConverter : public EnumTextConverter
```
**F#**
``` F#
type EnumTextConverter<'T when 'T : Enum> = 
    class
        inherit EnumTextConverter
    end
```
**J#**
``` J#
J# supports the use of generic APIs, but not the declaration of new ones.
```
**X#**
``` X#
 CLASS EnumTextConverter<T> INHERIT EnumTextConverter
WHERE T : Enum

```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>  →  <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter" target="_blank" rel="noopener noreferrer">EnumConverter</a>  →  <a href="54943335-1067-9956-d948-87b7b16292c8">EnumTextConverter</a>  →  EnumTextConverter(T)</td></tr>
</table>



#### Type Parameters
<dl><dt /><dd /></dl>

## Remarks
This converter is used to display specialized text in the PropertyGrid where the text is tied to the elements of an Enum. Use the <a href="a124cd8d-e6d6-7292-ce4c-32149a557b1c">EnumTextAttribute</a> to attach the text to the Enum elements. It uses the specified enum type set as a generic type for the class.

## Constructors
<table>
<tr>
<td><a href="e4ba0391-fdfb-6fac-bb57-5ba24984df4c">EnumTextConverter(T)</a></td>
<td>Initializes a new instance of the <a href="54943335-1067-9956-d948-87b7b16292c8">EnumTextConverter</a> class.</td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter.comparer" target="_blank" rel="noopener noreferrer">Comparer</a></td>
<td>Gets an <a href="https://learn.microsoft.com/dotnet/api/system.collections.icomparer" target="_blank" rel="noopener noreferrer">IComparer</a> that can be used to sort the values of the enumeration.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter" target="_blank" rel="noopener noreferrer">EnumConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter.enumtype" target="_blank" rel="noopener noreferrer">EnumType</a></td>
<td>Specifies the type of the enumerator this converter is associated with.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter" target="_blank" rel="noopener noreferrer">EnumConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter.values" target="_blank" rel="noopener noreferrer">Values</a></td>
<td>Gets or sets a <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.standardvaluescollection" target="_blank" rel="noopener noreferrer">TypeConverter.StandardValuesCollection</a> that specifies the possible values for the enumeration.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter" target="_blank" rel="noopener noreferrer">EnumConverter</a>)</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.canconvertfrom#system-componentmodel-typeconverter-canconvertfrom(system-type)" target="_blank" rel="noopener noreferrer">CanConvertFrom(Type)</a></td>
<td>Returns whether this converter can convert an object of the given type to the type of this converter.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="44b120e6-34ac-c22c-df67-0864fc01a3d0">CanConvertFrom(ITypeDescriptorContext, Type)</a></td>
<td>Determines whether this instance can convert from the specified context.<br />(Inherited from <a href="54943335-1067-9956-d948-87b7b16292c8">EnumTextConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.canconvertto#system-componentmodel-typeconverter-canconvertto(system-type)" target="_blank" rel="noopener noreferrer">CanConvertTo(Type)</a></td>
<td>Returns whether this converter can convert the object to the specified type.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="8fc06e99-d97b-5923-85b7-4e634a4262df">CanConvertTo(ITypeDescriptorContext, Type)</a></td>
<td>Determines whether this instance can convert to the specified context.<br />(Inherited from <a href="54943335-1067-9956-d948-87b7b16292c8">EnumTextConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.convertfrom#system-componentmodel-typeconverter-convertfrom(system-object)" target="_blank" rel="noopener noreferrer">ConvertFrom(Object)</a></td>
<td>Converts the given value to the type of this converter.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="5f03f529-6dce-a038-0b87-b0e66ce4223c">ConvertFrom(ITypeDescriptorContext, CultureInfo, Object)</a></td>
<td>Converts from String or int to Enum.<br />(Inherited from <a href="54943335-1067-9956-d948-87b7b16292c8">EnumTextConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.convertfrominvariantstring#system-componentmodel-typeconverter-convertfrominvariantstring(system-string)" target="_blank" rel="noopener noreferrer">ConvertFromInvariantString(String)</a></td>
<td>Converts the given string to the type of this converter, using the invariant culture.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.convertfrominvariantstring#system-componentmodel-typeconverter-convertfrominvariantstring(system-componentmodel-itypedescriptorcontext-system-string)" target="_blank" rel="noopener noreferrer">ConvertFromInvariantString(ITypeDescriptorContext, String)</a></td>
<td>Converts the given string to the type of this converter, using the invariant culture and the specified context.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.convertfromstring#system-componentmodel-typeconverter-convertfromstring(system-string)" target="_blank" rel="noopener noreferrer">ConvertFromString(String)</a></td>
<td>Converts the specified text to an object.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.convertfromstring#system-componentmodel-typeconverter-convertfromstring(system-componentmodel-itypedescriptorcontext-system-string)" target="_blank" rel="noopener noreferrer">ConvertFromString(ITypeDescriptorContext, String)</a></td>
<td>Converts the given text to an object, using the specified context.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.convertfromstring#system-componentmodel-typeconverter-convertfromstring(system-componentmodel-itypedescriptorcontext-system-globalization-cultureinfo-system-string)" target="_blank" rel="noopener noreferrer">ConvertFromString(ITypeDescriptorContext, CultureInfo, String)</a></td>
<td>Converts the given text to an object, using the specified context and culture information.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.convertto#system-componentmodel-typeconverter-convertto(system-object-system-type)" target="_blank" rel="noopener noreferrer">ConvertTo(Object, Type)</a></td>
<td>Converts the given value object to the specified type, using the arguments.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="15815e51-ceb2-2f24-5167-fa7981909d44">ConvertTo(ITypeDescriptorContext, CultureInfo, Object, Type)</a></td>
<td>Converts to an int or string from an enum.<br />(Inherited from <a href="54943335-1067-9956-d948-87b7b16292c8">EnumTextConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.converttoinvariantstring#system-componentmodel-typeconverter-converttoinvariantstring(system-object)" target="_blank" rel="noopener noreferrer">ConvertToInvariantString(Object)</a></td>
<td>Converts the specified value to a culture-invariant string representation.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.converttoinvariantstring#system-componentmodel-typeconverter-converttoinvariantstring(system-componentmodel-itypedescriptorcontext-system-object)" target="_blank" rel="noopener noreferrer">ConvertToInvariantString(ITypeDescriptorContext, Object)</a></td>
<td>Converts the specified value to a culture-invariant string representation, using the specified context.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.converttostring#system-componentmodel-typeconverter-converttostring(system-object)" target="_blank" rel="noopener noreferrer">ConvertToString(Object)</a></td>
<td>Converts the specified value to a string representation.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.converttostring#system-componentmodel-typeconverter-converttostring(system-componentmodel-itypedescriptorcontext-system-object)" target="_blank" rel="noopener noreferrer">ConvertToString(ITypeDescriptorContext, Object)</a></td>
<td>Converts the given value to a string representation, using the given context.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.converttostring#system-componentmodel-typeconverter-converttostring(system-componentmodel-itypedescriptorcontext-system-globalization-cultureinfo-system-object)" target="_blank" rel="noopener noreferrer">ConvertToString(ITypeDescriptorContext, CultureInfo, Object)</a></td>
<td>Converts the given value to a string representation, using the specified context and culture information.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.createinstance#system-componentmodel-typeconverter-createinstance(system-collections-idictionary)" target="_blank" rel="noopener noreferrer">CreateInstance(IDictionary)</a></td>
<td>Re-creates an <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a> given a set of property values for the object.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.createinstance#system-componentmodel-typeconverter-createinstance(system-componentmodel-itypedescriptorcontext-system-collections-idictionary)" target="_blank" rel="noopener noreferrer">CreateInstance(ITypeDescriptorContext, IDictionary)</a></td>
<td>Creates an instance of the type that this <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a> is associated with, using the specified context, given a set of property values for the object.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="1892afd1-66b9-16fb-e65d-167e4176a3dd">Dispose()</a></td>
<td>Releases unmanaged and - optionally - managed resources.<br />(Inherited from <a href="54943335-1067-9956-d948-87b7b16292c8">EnumTextConverter</a>)</td></tr>
<tr>
<td><a href="6c77b956-f2d4-d4a7-c2e9-895ba29638e9">Dispose(Boolean)</a></td>
<td>Releases unmanaged and - optionally - managed resources.<br />(Inherited from <a href="54943335-1067-9956-d948-87b7b16292c8">EnumTextConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td>
<td>Determines whether the specified object is equal to the current object.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td>
<td>Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getconvertfromexception" target="_blank" rel="noopener noreferrer">GetConvertFromException</a></td>
<td>Returns an exception to throw when a conversion cannot be performed.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getconverttoexception" target="_blank" rel="noopener noreferrer">GetConvertToException</a></td>
<td>Returns an exception to throw when a conversion cannot be performed.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getcreateinstancesupported#system-componentmodel-typeconverter-getcreateinstancesupported" target="_blank" rel="noopener noreferrer">GetCreateInstanceSupported()</a></td>
<td>Returns whether changing a value on this object requires a call to the <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.createinstance#system-componentmodel-typeconverter-createinstance(system-collections-idictionary)" target="_blank" rel="noopener noreferrer">CreateInstance(IDictionary)</a> method to create a new value.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getcreateinstancesupported#system-componentmodel-typeconverter-getcreateinstancesupported(system-componentmodel-itypedescriptorcontext)" target="_blank" rel="noopener noreferrer">GetCreateInstanceSupported(ITypeDescriptorContext)</a></td>
<td>Returns whether changing a value on this object requires a call to <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.createinstance#system-componentmodel-typeconverter-createinstance(system-collections-idictionary)" target="_blank" rel="noopener noreferrer">CreateInstance(IDictionary)</a> to create a new value, using the specified context.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td>
<td>Serves as the default hash function.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getproperties#system-componentmodel-typeconverter-getproperties(system-object)" target="_blank" rel="noopener noreferrer">GetProperties(Object)</a></td>
<td>Returns a collection of properties for the type of array specified by the value parameter.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getproperties#system-componentmodel-typeconverter-getproperties(system-componentmodel-itypedescriptorcontext-system-object)" target="_blank" rel="noopener noreferrer">GetProperties(ITypeDescriptorContext, Object)</a></td>
<td>Returns a collection of properties for the type of array specified by the value parameter, using the specified context.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getproperties#system-componentmodel-typeconverter-getproperties(system-componentmodel-itypedescriptorcontext-system-object-system-attribute())" target="_blank" rel="noopener noreferrer">GetProperties(ITypeDescriptorContext, Object, Attribute[])</a></td>
<td>Returns a collection of properties for the type of array specified by the value parameter, using the specified context and attributes.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getpropertiessupported#system-componentmodel-typeconverter-getpropertiessupported" target="_blank" rel="noopener noreferrer">GetPropertiesSupported()</a></td>
<td>Returns whether this object supports properties.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getpropertiessupported#system-componentmodel-typeconverter-getpropertiessupported(system-componentmodel-itypedescriptorcontext)" target="_blank" rel="noopener noreferrer">GetPropertiesSupported(ITypeDescriptorContext)</a></td>
<td>Returns whether this object supports properties, using the specified context.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getstandardvalues#system-componentmodel-typeconverter-getstandardvalues" target="_blank" rel="noopener noreferrer">GetStandardValues()</a></td>
<td>Returns a collection of standard values from the default context for the data type this type converter is designed for.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter.getstandardvalues#system-componentmodel-enumconverter-getstandardvalues(system-componentmodel-itypedescriptorcontext)" target="_blank" rel="noopener noreferrer">GetStandardValues(ITypeDescriptorContext)</a></td>
<td>Gets a collection of standard values for the data type this validator is designed for.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter" target="_blank" rel="noopener noreferrer">EnumConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getstandardvaluesexclusive#system-componentmodel-typeconverter-getstandardvaluesexclusive" target="_blank" rel="noopener noreferrer">GetStandardValuesExclusive()</a></td>
<td>Returns whether the collection of standard values returned from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getstandardvalues#system-componentmodel-typeconverter-getstandardvalues" target="_blank" rel="noopener noreferrer">GetStandardValues()</a> is an exclusive list.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter.getstandardvaluesexclusive#system-componentmodel-enumconverter-getstandardvaluesexclusive(system-componentmodel-itypedescriptorcontext)" target="_blank" rel="noopener noreferrer">GetStandardValuesExclusive(ITypeDescriptorContext)</a></td>
<td>Gets a value indicating whether the list of standard values returned from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getstandardvalues#system-componentmodel-typeconverter-getstandardvalues" target="_blank" rel="noopener noreferrer">GetStandardValues()</a> is an exclusive list using the specified context.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter" target="_blank" rel="noopener noreferrer">EnumConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.getstandardvaluessupported#system-componentmodel-typeconverter-getstandardvaluessupported" target="_blank" rel="noopener noreferrer">GetStandardValuesSupported()</a></td>
<td>Returns whether this object supports a standard set of values that can be picked from a list.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter.getstandardvaluessupported#system-componentmodel-enumconverter-getstandardvaluessupported(system-componentmodel-itypedescriptorcontext)" target="_blank" rel="noopener noreferrer">GetStandardValuesSupported(ITypeDescriptorContext)</a></td>
<td>Gets a value indicating whether this object supports a standard set of values that can be picked from a list using the specified context.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter" target="_blank" rel="noopener noreferrer">EnumConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.gettype" target="_blank" rel="noopener noreferrer">GetType</a></td>
<td>Gets the <a href="https://learn.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.isvalid#system-componentmodel-typeconverter-isvalid(system-object)" target="_blank" rel="noopener noreferrer">IsValid(Object)</a></td>
<td>Returns whether the given value object is valid for this type.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter.isvalid#system-componentmodel-enumconverter-isvalid(system-componentmodel-itypedescriptorcontext-system-object)" target="_blank" rel="noopener noreferrer">IsValid(ITypeDescriptorContext, Object)</a></td>
<td>Gets a value indicating whether the given object value is valid for this type.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter" target="_blank" rel="noopener noreferrer">EnumConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td>
<td>Creates a shallow copy of the current <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter.sortproperties" target="_blank" rel="noopener noreferrer">SortProperties</a></td>
<td>Sorts a collection of properties.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.typeconverter" target="_blank" rel="noopener noreferrer">TypeConverter</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.tostring" target="_blank" rel="noopener noreferrer">ToString</a></td>
<td>Returns a string that represents the current object.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
</table>

## See Also


#### Reference
<a href="47340f83-a85e-140f-1a32-2c7426b456f5">PropertyGridHelpers.Converters Namespace</a>  
<a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter" target="_blank" rel="noopener noreferrer">EnumConverter</a>  
<a href="https://learn.microsoft.com/dotnet/api/system.idisposable" target="_blank" rel="noopener noreferrer">IDisposable</a>  
<a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.enumconverter" target="_blank" rel="noopener noreferrer">EnumConverter</a>  
