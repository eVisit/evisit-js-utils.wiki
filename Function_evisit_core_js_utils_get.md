### <a href="#function-get"></a>function get(obj, path[, <i>defaultValue</i>])
> #### Parameters
>  * **obj** 
>    * (<i>Object</i>) <a href="Type_evisit_core_js_utils_get_obj_object#type-Object">&gt;&gt;&gt;</a> Object to get property from
>  * **path** 
>    * (<i>String</i>) Dot notation path to evaluate
>  * **defaultValue** <i>[optional]</i>
>    * (<i>*</i>) Specify a default value to return if the requested property is not found, is null, undefined, NaN or !isFinite
> 
> #### Return value
> * (<i>*</i>) Return property specified by path
> 
> #### Description
> 
> 
> #### See Also
>  * <a href="Function_evisit_core_js_utils_set#function-set">set</a>
> 
> #### Examples
>  ```javascript
> var obj = {hello: {world: "!!!"}, arr:[[1,2],3,4,5]};
> utils.get(obj, 'hello.world'); //!!!
> utils.get(obj, "some.key.that.doesn't.exist", 'not found'); //not found
> utils.get(obj, "arr[0][0]"); //1
> utils.get(obj, "arr[1]"); //3
>  ```
> 
> 
---
