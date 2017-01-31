### <a href="Function_evisit_core_js_data_extend.md#function-extend"></a>function extend([<i>flags</i>[, <i>args...</i>]])
> #### Parameters
>  * **flags** <i>[optional]</i>
>    * (<i>Object</i>) <a href="Type_evisit_core_js_data_extend_flags_object.md#type-Object">&gt;&gt;&gt;</a> Will be considered the first of <b>args</b>
>    * (<i>Boolean</i>) If true this is a deep copy
>    * (<i>Number</i>) This is a bitwise combination of flags. Flags include: evisit-core-js.data.extend.DEEP, evisit-core-js.data.extend.NO_OVERWRITE, and evisit-core-js.data.extend.FILTER. If the 'FILTER' flag is specified the 2nd argument is expected to be a function to assist in which keys to copy
>  * **args...** <i>[optional]</i>
>    * (<i>Object</i>) <a href="Type_evisit_core_js_data_extend_args_object.md#type-Object">&gt;&gt;&gt;</a> Objects to copy into base object. First object in the argument list is the base object.
>    * (<i>Function</i>) <a href="Type_evisit_core_js_data_extend_args_function.md#type-Function">&gt;&gt;&gt;</a> If the second argument is a function and the bitwise flag "FILTER" is set then this function will be the callback used to filter the keys of objects during copy
> 
> #### Return value
> * (<i>Object</i>) Base object with all other objects merged into it
> 
> #### Description
> Extend (copy) objects into base object. This should ALWAYS be used instead of jQuery.extend
> 	because it is faster, and more importantly because it WILL NOT mangle instantiated
> 	sub-objects.
> 
> 
---
