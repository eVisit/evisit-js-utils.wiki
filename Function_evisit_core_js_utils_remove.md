### <a href="Function_evisit_core_js_utils_remove.md#function-remove"></a>function remove(obj, path)
> #### Parameters
>  * **obj** 
>    * (<i>Object</i>) <a href="Type_evisit_core_js_utils_remove_obj_object.md#type-Object">&gt;&gt;&gt;</a> Object to remove property from
>  * **path** 
>    * (<i>String</i>) Dot notation path to evaluate
> 
> #### Return value
> * (<i>*</i>) Return property value of removed key specified by path
> 
> #### Description
> 
> 
> #### See Also
>  * 
> 
> #### Examples
>  ```javascript
> var obj = {hello: {world: "!!!"}, arr:[[1,2],3,4,5]};
> evisit-core-js.remove(obj, 'hello.world'); //obj === {hello: {}, arr:[[1,2],3,4,5]}
>  ```
> 
> 
---
