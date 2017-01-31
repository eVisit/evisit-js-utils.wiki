### <a href="Function_evisit_core_js_utils_set.md#function-set"></a>function set(obj, path, value)
> #### Parameters
>  * **obj** 
>    * (<i>Object</i>) <a href="Type_evisit_core_js_utils_set_obj_object.md#type-Object">&gt;&gt;&gt;</a> Object to set property on
>  * **path** 
>    * (<i>String</i>) Dot notation path to evaluate
>  * **value** 
>    * (<i>*</i>) Value to set
> 
> #### Return value
> * (<i>String</i>) Return the actual final path (relative to the base object) where the property was set. This is useful if property was pushed into an array; the actual array index will be returned as part of the final path
> 
> #### Description
> 
> 
> > #### Notes
>  * With empty array notation in a specified path (i.e my.array.key[]) the value will be appended to the array specified
> 
> #### See Also
>  * <a href="Function_evisit_core_js_utils_set.md#function-get">evisit-core-js.get</a>
> 
> #### Examples
>  ```javascript
> var obj = {};
> evisit-core-js.set(obj, 'hello.world', '!!!'); //hello.world
> evisit-core-js.set(set, "arr[]", [1]); //arr[0]
> evisit-core-js.set(obj, "arr[0][1]", 2); //arr[0][1]
> evisit-core-js.set(obj, "arr[]", 3); //arr[1]
>  ```
> 
> 
---
