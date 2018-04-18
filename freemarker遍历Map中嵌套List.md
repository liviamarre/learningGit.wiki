```
<#assign key_list = result?keys/>
<#assign value_list = result?values/>
<#list key_list  as key>
	<div>----${key.name}</div>
	<#assign seq_index = key_list?seq_index_of(key) />
	<#assign key_value = value_list[seq_index]/>
	<#list key_value as item>
		<div>
		${item.itemNo!''}
		${item.productName!''}
		${item.productSpecification!''}
		${item.productProductingArea!''}
		${item.productBrand!''}
		${item.productDescription!''}
		${item.price!0}
		${item.quantity!1}
		</div>
	</#list>
</#list>
```