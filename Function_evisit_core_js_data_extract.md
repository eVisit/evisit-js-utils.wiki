### <a href="Function_evisit_core_js_data_extract.md#function-extract"></a>function extract(key[, <i>args...</i>])
> #### Parameters
>  * **key** 
>    * (<i>String</i>) Key to extract from all objects
>  * **args...** <i>[optional]</i>
>    * (<i>Object</i>) <a href="Type_evisit_core_js_data_extract_args_object.md#type-Object">&gt;&gt;&gt;</a> Array(s) to extract from
> 
> #### Return value
> * (<i>Object</i>) Array of extracted properties. If the property wasn't found the array element will be 'undefined'.
> 
> #### Description
> Extracts elements from an Array of Objects (not parts from a String). This is not the same as 
> 
> #### See Also
>  * 
>  * <a href="Function_evisit_core_js_data_extract.md#function-toLookup">evisit-core-js.data.toLookup</a>
> 
> #### Examples
>  ```javascript
> var myParts = extract('id', [
>  {
>    id:'derp',
>    field: 'derp'
>  },
>  {
>    id:'dog',
>    field: 'dog'
>  },
>  {
>    id:'cat',
>    field: 'cat'
>  }
> ], [
>  {
>    id:'another',
>    field: 'another'
>  },
>  {
>    id:'field',
>    field: 'field'
>  }
> ]);
> myParts === ['derp','dog','cat','another','field'];
>  ```
> 
> 
---
