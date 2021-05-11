## Virtual Signature Endpoints
URL endpoints listed below reference **https://portal.virtualsignature.com**

### 1. Request Authorisation (api/requestauth)    *
> * Before using an application for the first time the user must authorise use of it.
> * POST
> #### Headers
> 1. api_key            // Your Api Key
> 2. application_key    // Application Key for the required application
> 3. user_email         // email address of user you are requesting access for
> #### Success Response:
> * status => success
> *auth_link => A link for user to authorise
> #### Error Response:
> * status => failure
> * reason => a reason why the user autherisation can not be made

### 2. Create User login    *
> Once a user has accepted your authorisation request you must now generate a session key for each time they wish to use your application. This session key will then be valid for 1 hour.
> The session key and application key are then used in the header for all subsequent API calls.

### 3. Check User Session    *
> Once a session has been created you can check the user deatils and expiry timestamp

### 4. Sending a document with signatures    *
> * Send up to 12* documents to parties for signature, SecureCode SMS can be included where required. (Document limit is defined by your licence)
> Tags can be placed for the positioning signatures, initials and other form fields
> For more detailed information on the usage of Smart–Tags please Click Here
> If no tags are supplied for a party then a signature tag will be positioned beneath the last occurence of text/images on the final page of each supplied document.
> If there is not enough space to fit signatures below the content then a new blank page will be inserted. The same applies for if a witness party is included and a witness block tag has not been included in the document.
> If the document does not require a printed signature/witness block then the "no_signatures" option must be set to true in the files information.
> A Date stamp can also be placed on the document, this is not tied to a party and will print the completion date of the transaction. The stamp required for a date is {{date}}.

### 5. Create a link to add fields to a transaction    *
> Upload up to 12* documents and return a link (valid for 5 minutes) that will take you to the "Document Editor" screen to add fields if required then send the document or save as a template.

### 6. Retrieve transaction ID from editor link ID    *
> Use a returned editor link id to retrieve a transaction id.

### 7. Get the status of a transaction status that has been sent with the wait flag set to false      *
> Return current status, status could be success, processing or failure

# Parties    **
### 8. Create party instance prior to sending a transaction    *
>Create an instance of a party before sending a transaction. This is only required when using the embeded signature block functionality. The first name, surname and email address of the party can be supplied to prefill the inputs in the embeded block.

# Documents
### 9. Retrieve status and log for a transaction    *
> Get status detailed log information for a given transaction

### 10. Retrieve a list of pending transactions    *
> Retrieve a list of your pending transactions with data including status and last update.
If applicable Failure status information is also returned for transactions sent with the wait flag set to "false". Failure information is only available for 3 days after the transaction was sent.
A limit of 5000 records can be retrieved per request.

### 11. Retrieve a list of completed transactions    *
> Retrieve a list of your completed transactions with data including status and last update
A limit of 5000 records can be retrieved per request.

### 12. Retrieve completed transaction files    *
> Get the completed PDFs for a given transaction (any attachments are also included)

### 13. Retrieve completed audit log    *
> Get the completed audit log PDF

### 14. Cancel a transaction    *
> Cancel a given transaction

### 15. Resend Transaction Emails    *
> Resend the transaction emails to parties for a given transaction, if party is not specified emails are resent to all parties

### 16. Retrieve queries made on a transastion      *
> Get query information for a given transaction

### 17. Purge files for a completed/cancelled transaction    *
> Remove files from server for given transaction. Transaction must have been completed or cancelled. (All files are purged after 90 days by default)

### 18. Reassign transaction signoff    *
> When transaction is awaiting completion sign–off from sender assign another person sign–off rights.
Transaction must have been set for sender completion rights and be completed by all parties.

### 19. Get a list of templates    *
> List of transactions stored in your template library that can be sent for eSignature

### 20. Send a template from your library    *
> Select a template from your library using a library ID

### 21. Remove a template from your library    *
> Remove a template from your library that you on longer require.

### 22. Retrieve a list of sub users on your account    *
> View a list of Sub Users on your account along with the status and last account usage.

### 23. Send an invite to a new sub user    *
> Invite a new sub user onto your account (providing you have enough spaces in your licence)

### 24. Retrieve a list of availble HTML Forms    *
> Retrieve a list of HTML forms that can be sent to parties to complete.

### 25. Retrieve tag and field information for a form    *
> Retrieve a list of tags and form fields that appear in the requested form.

### 26. Send an HTML form
> Send an HTML form from your library for parties to complete and return.

### 27. Retrieve HTML Form Data
> Get data from HTML forms in JSON format, the forms must be part of a completed transaction

### 28. Send a Smartlink request
> Send a SmartLink form request to a recipient for them to fill in the requested details and have them returned.

### 29. Retrieve data from a smartlink form
> Retrieve data from a smartlink form that has been completed by the recipient

### 30. Retrieve status of all SmartLink forms sent
> Retrieve completion status and data of all SmartLink forms that have been sent

### 31. Add smartlink data from an external source
> Add smartlink data records from an external source

### 32. Get supplied SmartLink data
> Retrieve smartlink data records