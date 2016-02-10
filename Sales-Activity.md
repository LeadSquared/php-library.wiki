### Add a Product 

`$leadsquared->create_product($json_data);`

Using this function you can create/add a product in your Leadsquared Account'

`$json_data = '{
    "ProductSku": "Your product's unique SKU/ID",
    "Name": "Name of your product",
    "Description": "Description/Notes"
}';`

"ProductSku":- products unique Sku.
"Name":- Name of the product.
"Description":- Description of the product.

### Updating existing Product

`$leadsquared->update_product($json_data);`

Using this function you can update existing product in your Leadsquared Account'

`$json_data = '{
    "ProductId ": "ID of the product",
    "ProductSku": "Your product's unique SKU/ID",
    "Name": "Name of your product",
    "Description": "Description/Notes"
}';`

"ProductId":- is the id of product which is create when you add product in leadsquared, not to be confused by ProductSku which is provided while creating product.


### Retrieve list of Products

`$leadsquared->retrieve_products($json_data);`

Using this function you can retrieve the list of product in your leadsquared account

#### Option 1

`$json_data='{
    "Parameter": {
        "SearchText": "Product"
    },
    "Sorting": {
        "ColumnName": "ModifiedOn",
        "Direction": "1"
    },
    "Paging": {
        "PageIndex": 1,
        "PageSize": 10
    }
}';`

Where you provide "SearchText" 
Example 
`"Parameter": {
        "SearchText": "Samsung"
    },`
This will show all the product's which has word samsung in it 

#### Option 2

`$json_data = '{
    "Parameter": {
        "Id": ""
    },
    "Sorting": {
        "ColumnName": "ModifiedOn",
        "Direction": "1"
    },
    "Paging": {
        "PageIndex": 1,
        "PageSize": 10
    }
}'`

Here you can provide  Id, ProductSku or Name:

Example

`"Parameter": {
        "ProductSku": ""
    }`

### Add a Sales Activity to a Lead

`$leadsquared->add_sales_activity($json_data);`

Using this function you can post sales activity to lead

`$json_data = '{
    "ProspectId": "ID of the lead on which this activity is to be posted",
    "ProductSku": "ID of the product which was sold",
    "Revenue": Revenue as number,
    "SalesOwnerEmail": "who sold the deal? Email Id of the user",
    "SalesDate": "date of sale in yyyy-MM-dd HH:mm:ss format"
}';`

   "ProspectId":- ID of the lead on which this activity is to be posted.
    "ProductId":- ID of the product which was sold.
    "Revenue":- Revenue as number.
    "SalesOwner":- Who sold the deal? ID of the user, You can get it id of user by using function `$leadsquared->get_user_by_email($email);` or ``$leadsquared->get_users();`
    "SalesDate":- date of sale in yyyy-MM-dd HH:mm:ss format.

### Update an existing Sales Activity

`$leadsquared->update_sales_activity($json_data)`;

You can update Sales Activity 

`$json_data = '{
    "Id": "Id of the Sales Activity",
    "ProspectId": "ProspectId",
    "ProductId": "ProductId",
    "Revenue": Revenue Number,
    "SalesOwner": "SalesOwnerUserId",
    "SalesDate": "Date of Sale"
}'`

Id:- The id of Sales activity you want to update.

### Delete Product

`$leadsquared->delete_product($product_id);`

Using this function you can delete an existing product in leadsquared by providing product id

