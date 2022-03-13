Item
| Mapping | Description | URL | Request Parameters | Return |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| Post | Create | /item/ | String name, int price, int point, int returnPolicy, boolean pickup, int inStoreQuantity | ItemDto | 
| Get | Read by id | /item/{id} | - | ItemDto | 
| Get | Read all | /item/all | - | List\<ItemDto\> |
| Patch | Update | /item/{id} | String name, int price, int point, int returnPolicy, boolean pickup, int inStoreQuantity | ItemDto | 
| Delete | Delete | /item/delete/{id} | - | boolean | 

Quantity
| Mapping | Description | URL | Request Parameters | Return |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| Post | Create | /quantity/ | int count, int itemId, int cartId | QuantityDto | 
| Get | Read by id | /quantity/{id} | - | QuantityDto | 
| Get | Read all | /quantity/all | - | List\<QuantityDto\> |
| Patch | Update | /quantity/{id} | int count, int itemId, int cartId | QuantityDto | 
| Delete | Delete | /quantity/delete/{id} | - | QuantityDto | 