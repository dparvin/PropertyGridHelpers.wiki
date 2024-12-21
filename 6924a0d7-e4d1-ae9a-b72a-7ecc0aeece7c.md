# CollectionUIEditor&lt;T&gt; Class


Generic class for dealing with a list of items of a specific type



## Definition
**Namespace:** <a href="55b08ecb-508b-2ac2-ccf8-f0a0f5119782">PropertyGridHelpers.UIEditors</a>  
**Assembly:** PropertyGridHelpers (in PropertyGridHelpers.dll) Version: 1.0.0+a681a072c5ae61baab02aed909d1baa35f16ae17

**C#**
``` C#
public class CollectionUIEditor<T> : CollectionEditor

```
**VB**
``` VB
Public Class CollectionUIEditor(Of T)
	Inherits CollectionEditor
```
**C++**
``` C++
generic<typename T>
public ref class CollectionUIEditor : public CollectionEditor
```
**F#**
``` F#
type CollectionUIEditor<'T> = 
    class
        inherit CollectionEditor
    end
```
**J#**
``` J#
J# supports the use of generic APIs, but not the declaration of new ones.
```
**X#**
``` X#
 CLASS CollectionUIEditor<T> INHERIT CollectionEditor

```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  <a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor" target="_blank" rel="noopener noreferrer">UITypeEditor</a>  →  <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>  →  CollectionUIEditor(T)</td></tr>
</table>



#### Type Parameters
<dl><dt /><dd>type of item in the list</dd></dl>

## Constructors
<table>
<tr>
<td><a href="92cceaef-1d57-19fe-5ba1-e102cf6da3e7">CollectionUIEditor(T)</a></td>
<td>Initializes a new instance of the CollectionUIEditor(T) class.</td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.collectionitemtype" target="_blank" rel="noopener noreferrer">CollectionItemType</a></td>
<td>Gets the data type of each item in the collection.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.collectiontype" target="_blank" rel="noopener noreferrer">CollectionType</a></td>
<td>Gets the data type of the collection object.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.context" target="_blank" rel="noopener noreferrer">Context</a></td>
<td>Gets a type descriptor that indicates the current context.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.helptopic" target="_blank" rel="noopener noreferrer">HelpTopic</a></td>
<td>Gets the Help keyword to display the Help topic or topic list for when the editor's dialog box Help button or the F1 key is pressed.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor.isdropdownresizable" target="_blank" rel="noopener noreferrer">IsDropDownResizable</a></td>
<td>Gets a value indicating whether drop-down editors should be resizable by the user.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor" target="_blank" rel="noopener noreferrer">UITypeEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.newitemtypes" target="_blank" rel="noopener noreferrer">NewItemTypes</a></td>
<td>Gets the available types of items that can be created for this collection.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.cancelchanges" target="_blank" rel="noopener noreferrer">CancelChanges</a></td>
<td>Cancels changes to the collection.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.canremoveinstance" target="_blank" rel="noopener noreferrer">CanRemoveInstance</a></td>
<td>Indicates whether original members of the collection can be removed.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.canselectmultipleinstances" target="_blank" rel="noopener noreferrer">CanSelectMultipleInstances</a></td>
<td>Indicates whether multiple collection items can be selected at once.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.createcollectionform" target="_blank" rel="noopener noreferrer">CreateCollectionForm</a></td>
<td>Creates a new form to display and edit the current collection.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.createcollectionitemtype" target="_blank" rel="noopener noreferrer">CreateCollectionItemType</a></td>
<td>Gets the data type that this collection contains.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="51488d23-f578-d7b0-9dc1-12c2bd192524">CreateInstance</a></td>
<td>Creates the instance.<br />(Overrides <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.createinstance" target="_blank" rel="noopener noreferrer">CollectionEditor.CreateInstance(Type)</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.createnewitemtypes" target="_blank" rel="noopener noreferrer">CreateNewItemTypes</a></td>
<td>Gets the data types that this collection editor can contain.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.destroyinstance" target="_blank" rel="noopener noreferrer">DestroyInstance</a></td>
<td>Destroys the specified instance of the object.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor.editvalue#system-drawing-design-uitypeeditor-editvalue(system-iserviceprovider-system-object)" target="_blank" rel="noopener noreferrer">EditValue(IServiceProvider, Object)</a></td>
<td>Edits the value of the specified object using the editor style indicated by the <a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor.geteditstyle#system-drawing-design-uitypeeditor-geteditstyle" target="_blank" rel="noopener noreferrer">GetEditStyle()</a> method.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor" target="_blank" rel="noopener noreferrer">UITypeEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.editvalue#system-componentmodel-design-collectioneditor-editvalue(system-componentmodel-itypedescriptorcontext-system-iserviceprovider-system-object)" target="_blank" rel="noopener noreferrer">EditValue(ITypeDescriptorContext, IServiceProvider, Object)</a></td>
<td>Edits the value of the specified object using the specified service provider and context.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td>
<td>Determines whether the specified object is equal to the current object.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td>
<td>Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.getdisplaytext" target="_blank" rel="noopener noreferrer">GetDisplayText</a></td>
<td>Retrieves the display text for the given list item.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor.geteditstyle#system-drawing-design-uitypeeditor-geteditstyle" target="_blank" rel="noopener noreferrer">GetEditStyle()</a></td>
<td>Gets the editor style used by the <a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor.editvalue#system-drawing-design-uitypeeditor-editvalue(system-iserviceprovider-system-object)" target="_blank" rel="noopener noreferrer">EditValue(IServiceProvider, Object)</a> method.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor" target="_blank" rel="noopener noreferrer">UITypeEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.geteditstyle#system-componentmodel-design-collectioneditor-geteditstyle(system-componentmodel-itypedescriptorcontext)" target="_blank" rel="noopener noreferrer">GetEditStyle(ITypeDescriptorContext)</a></td>
<td>Gets the edit style used by the <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.editvalue#system-componentmodel-design-collectioneditor-editvalue(system-componentmodel-itypedescriptorcontext-system-iserviceprovider-system-object)" target="_blank" rel="noopener noreferrer">EditValue(ITypeDescriptorContext, IServiceProvider, Object)</a> method.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td>
<td>Serves as the default hash function.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.getitems" target="_blank" rel="noopener noreferrer">GetItems</a></td>
<td>Gets an array of objects containing the specified collection.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.getobjectsfrominstance" target="_blank" rel="noopener noreferrer">GetObjectsFromInstance</a></td>
<td>Returns a list containing the given object<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor.getpaintvaluesupported#system-drawing-design-uitypeeditor-getpaintvaluesupported" target="_blank" rel="noopener noreferrer">GetPaintValueSupported()</a></td>
<td>Indicates whether this editor supports painting a representation of an object's value.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor" target="_blank" rel="noopener noreferrer">UITypeEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor.getpaintvaluesupported#system-drawing-design-uitypeeditor-getpaintvaluesupported(system-componentmodel-itypedescriptorcontext)" target="_blank" rel="noopener noreferrer">GetPaintValueSupported(ITypeDescriptorContext)</a></td>
<td>Indicates whether the specified context supports painting a representation of an object's value within the specified context.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor" target="_blank" rel="noopener noreferrer">UITypeEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.getservice" target="_blank" rel="noopener noreferrer">GetService</a></td>
<td>Gets the requested service, if it is available.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.gettype" target="_blank" rel="noopener noreferrer">GetType</a></td>
<td>Gets the <a href="https://learn.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td>
<td>Creates a shallow copy of the current <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor.paintvalue#system-drawing-design-uitypeeditor-paintvalue(system-drawing-design-paintvalueeventargs)" target="_blank" rel="noopener noreferrer">PaintValue(PaintValueEventArgs)</a></td>
<td>Paints a representation of the value of an object using the specified <a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.paintvalueeventargs" target="_blank" rel="noopener noreferrer">PaintValueEventArgs</a>.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor" target="_blank" rel="noopener noreferrer">UITypeEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor.paintvalue#system-drawing-design-uitypeeditor-paintvalue(system-object-system-drawing-graphics-system-drawing-rectangle)" target="_blank" rel="noopener noreferrer">PaintValue(Object, Graphics, Rectangle)</a></td>
<td>Paints a representation of the value of the specified object to the specified canvas.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.drawing.design.uitypeeditor" target="_blank" rel="noopener noreferrer">UITypeEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.setitems" target="_blank" rel="noopener noreferrer">SetItems</a></td>
<td>Sets the specified array as the items of the collection.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor.showhelp" target="_blank" rel="noopener noreferrer">ShowHelp</a></td>
<td>Displays the default Help topic for the collection editor.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.tostring" target="_blank" rel="noopener noreferrer">ToString</a></td>
<td>Returns a string that represents the current object.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
</table>

## See Also


#### Reference
<a href="55b08ecb-508b-2ac2-ccf8-f0a0f5119782">PropertyGridHelpers.UIEditors Namespace</a>  
<a href="https://learn.microsoft.com/dotnet/api/system.componentmodel.design.collectioneditor" target="_blank" rel="noopener noreferrer">CollectionEditor</a>  
