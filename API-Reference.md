## Functions

<dl>
<dt><a href="#compactObject">compactObject()</a> ⇒ <code>object</code></dt>
<dd><p>compactObject         - deletes the empty valued properties from the object</p>
</dd>
<dt><a href="#recursiveOmit">recursiveOmit()</a> ⇒ <code>object</code></dt>
<dd><p>Removes the empty valued properties from the object recursively</p>
</dd>
<dt><a href="#deepExtend">deepExtend(target, source)</a> ⇒ <code>object</code></dt>
<dd><p>Similar to _.extend but does a deep extend</p>
</dd>
<dt><a href="#diffobject">diffobject(object1, object2)</a> ⇒ <code>object</code></dt>
<dd><p>Compares Object1 with Object2 and returns the different key-value pairs</p>
</dd>
<dt><a href="#convertCamelCaseToReadable">convertCamelCaseToReadable(s1)</a> ⇒</dt>
<dd><ul>
<li>If you combine more than two strings without any spaces between in it. It will make it readable by providing space between each and every string.</li>
</ul>
</dd>
</dl>

<a name="compactObject"></a>

## compactObject() ⇒ <code>object</code>
compactObject         - deletes the empty valued properties from the object

**Kind**: global function  
**Returns**: <code>object</code> - compactobj - object free from empty valued properties.  

| Type | Description |
| --- | --- |
| <code>Object</code> | The object |

<a name="recursiveOmit"></a>

## recursiveOmit() ⇒ <code>object</code>
Removes the empty valued properties from the object recursively

**Kind**: global function  
**Returns**: <code>object</code> - compactobj - object free from empty valued properties deep.  

| Type | Description |
| --- | --- |
| <code>Object</code> | The object. |

<a name="deepExtend"></a>

## deepExtend(target, source) ⇒ <code>object</code>
Similar to _.extend but does a deep extend

**Kind**: global function  
**Returns**: <code>object</code> - target   - Returns the target object which has the source object properties after merging it.  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>object</code> | The target object to which source object properties to be merged. |
| source | <code>object</code> | The source object properties which need's to be merged to target. |

<a name="diffobject"></a>

## diffobject(object1, object2) ⇒ <code>object</code>
Compares Object1 with Object2 and returns the different key-value pairs

**Kind**: global function  
**Returns**: <code>object</code> - diffobject - Returns the different key-value pairs in object1 and object2.  

| Param | Type | Description |
| --- | --- | --- |
| object1 | <code>string</code> | Enter object1 to compare with object2 |
| object2 | <code>string</code> | Enter object2 to compare with object1 |

<a name="convertCamelCaseToReadable"></a>

## convertCamelCaseToReadable(s1) ⇒
- If you combine more than two strings without any spaces between in it. It will make it readable by providing space between each and every string.

**Kind**: global function  
**Returns**: s1         - Returns the each and every string by separating with spaces in between it.  

| Param | Type | Description |
| --- | --- | --- |
| s1 | <code>string</code> | Enter camel case string to convert to readable. |

