### <a href="#function-remove"></a>function remove(obj, path)
> #### Parameters
>  * **obj** 
>    * (<i>Object</i>) <a href="Type_evisit_core_js_utils_remove_obj_object#type-Object">&gt;&gt;&gt;</a> Object to remove property from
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
>  * <a href="Function_evisit_core_js_utils_get#function-get">get</a>
> 
> #### Examples
>  ```javascript
> var obj = {hello: {world: "!!!"}, arr:[[1,2],3,4,5]};
> utils.remove(obj, 'hello.world'); //obj === {hello: {}, arr:[[1,2],3,4,5]}
>  ```
> 
> 
---
