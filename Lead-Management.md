### Lead Meta-data

`$leadsquared->get_meta_data();`

This function will return the list of all Lead fields in the form of JSON array. It will help you learn the schema of LeadSquared

The output will be an array of details of each lead. Example:

`[{"SchemaName":"mx_Webinar_Notes","DisplayName":"Webinar Comments","DataType":"Text","IsMandatory":false},]`

### Create Lead
`$leadsquared->create_lead($data);`

This function  will help you create a lead in LeadSquared.  You will need to supply at least one of FirstName, LastName or EmailAddress to create a lead. We recommend you always supply EmailAddress, since that uniquely identifies leads in LeadSquared.

`$data = '{ 
	"FirstName":"John",
	"LastName":"Smith",
	"EmailAddress":"john.smith@acmeconsulting.co",
	"Phone":"99999999999"
 }';`

### Update a Lead

`$leadsquared->update_lead($data,$leadId);`

This function will help you update a lead record with new details.  The details supplied here will overwrite the corresponding fields in the database. The lead id should be provided for the lead which need to be updated.

`$leadId = 'Id of the lead which need to updated';`

`$date = '{ 
                        "FirstName":"John",
                        "LastName":"Smith",
                        "EmailAddress":"john.smith@acmeconsulting.co",
                        "Phone":"99999999999"
                     }';`

### Create Or Update Lead

`$leadsquared->create_update_lead($data);`

This function will update the lead if it exists, else will create a new one. The function will match either email address or phone number to check the existence of the lead in the leadsquared. While matching for the phone number, if there are two leads matching the number provided, then it will update the first matched lead.

`Example $date = '{ 
                        "FirstName":"John",
                        "LastName":"Smith",
                        "EmailAddress":"john.smith@acmeconsulting.co",
                        "Phone":"99999999999",
                        "SearchBy":"EmailAddress"
                     }'; `

Note:- "SearchBy Parameter you have specify which scheme name should match Phone or EmailAddress based on this your lead will be updated"

### Convert a tracked visitor to Lead

`$leadsquared->convert_visitor($data,$leadId);`

This function is useful when you want to convert a tracked website visitor to Lead. The tracking Id is available using a JavaScript variable called MXCProspectId.  You can verify if your visitors are being tracked by looking for MXCProspectId variable in Console of Chrome broswer as shown below. If you see a unique value after you type MXCProspectId , it means that unknown viistors are being tracked.

<img class="aligncenter size-full wp-image-5680" src="http://help.leadsquared.com/wp-content/uploads/2014/02/MXCProspectId.png" alt="MXCProspectId" width="802" height="99">

Note:-"MXCProspectId is Lead Id"
`$leadId = <mxcprospectid>`
`$date = '{ 
                        "FirstName":"John",
                        "LastName":"Smith",
                        "EmailAddress":"john.smith@acmeconsulting.co",
                        "Phone":"99999999999"
                     }'; `

### Get a Lead by its email address

` $leadsquared->get_lead_by_email($email);`

This function will return the Lead details in the form of JSON array. 

The output will be an array of details of each lead. Example:

` {
ProspectID: "3xxxx0-fxxx-4xxx-bxx6-9xxxxxxx2"
FirstName: "XXXXX"
LastName: null
EmailAddress: "XXXXX@gmail.com"
Company: null
FirstLandingPageSubmissionId: null
FirstLandingPageSubmissionDate: null
OwnerId: "e2553ede-xxx-11e4-xxx-xxxxxa9700b4"
CreatedBy: "e2553ede-xxx-11e4-xxx-xxxxxa9700b4"
CreatedOn: "2015-07-31 06:35:37.000"
ModifiedBy: "e2553ede-xxx-11e4-xxx-xxxxxa9700b4"
ModifiedOn: "2015-08-04 05:21:23.000"
LeadConversionDate: null
StatusCode: "0"
StatusReason: "0"
IsLead: "1"
NotableEvent: "Modified"
NotableEventdate: "2015-08-04 05:21:23.000"
SourceReferrer: ""
LastVisitDate: null
OwnerIdName: "Syed Rizwan"
CreatedByName: "rizwan ali"
ModifiedByName: "rizwan ali"
IsStarredLead: "false"
}`

### 