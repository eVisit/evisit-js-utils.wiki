### <a href="Function_evisit_core_js_utils_sizeof.md#function-sizeOf"></a>function sizeOf(obj)
> #### Parameters
>  * **obj** 
>    * (<i>Object|String|Array</i>) <a href="Type_evisit_core_js_utils_sizeof_obj_object_string_array.md#type-Object|String|Array">&gt;&gt;&gt;</a> Object, Array, or String to report size on
> 
> #### Return value
> * (<i>Number</i>) Size / length of object
> 
> #### Description
> Return the size of an Object, Array or String. Size is ascertained in the following manner:<br>
>  1. If the object passed in has a "size" function, this will be called and the value returned will be the "size".
>  2. If the object is an Array or a String, return the "length"
>  3. If the object contains a "length" property, return that as the "size"
>  4. If the object is an instance of Object, return the number of "keys" the plain object contains
>  5. Otherwise return 0
> 
> 
---
