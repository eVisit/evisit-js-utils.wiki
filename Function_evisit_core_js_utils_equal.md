### <a href="#function-equal"></a>function equal(value[, <i>...values</i>])
> #### Parameters
>  * **value** 
>    * (<i>*</i>) Argument to compare
>  * **values** <i>[optional]</i>
>    * (<i>*</i>) Arguments to compare to `value`
> 
> #### Return value
> * (<i>*</i>) True if objects are equal / false otherwise
> 
> #### Description
> Deep compare two or more objects against each other to see if they are equal or not
>
> #### Notes
> If an object doesn't have the default Object.prototype.constructor (isn't a plain object) then the object is tested for strict equality and the .toString() between both objects is compared.
>
> #### See Also
>  * <a href="Function_evisit_core_js_utils_expectType#function-expectType">expectType</a>
> 
> 
---