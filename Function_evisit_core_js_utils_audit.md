### <a href="Function_evisit_core_js_utils_audit.md#function-audit"></a>function audit(obj[, <i>which</i>])
> #### Parameters
>  * **obj** 
>    * (<i>Object</i>) <a href="Type_evisit_core_js_utils_audit_obj_object.md#type-Object">&gt;&gt;&gt;</a> Object to get audit information on
>  * **which** <i>[optional]</i>
>    * (<i>String</i>) 'meta' or 'base'. If 'meta', get audit information on meta property updates. If 'base', get audit information on base property updates. If neither is specified, get the most recently updated (meta or base, whichever is most recent)
> 
> #### Return value
> * (<i>Object</i>) Meta information object, i.e {created: (timestamp), modified: (timestamp), updateCount: (count)}
> 
> #### Description
> 
> 
> 
---
