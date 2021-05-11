## Virtual Signature Endpoints
URL endpoints listed below reference **https://portal.virtualsignature.com**

### 1. Request Authorisation (/api/requestauth)    *
> * Before using an application for the first time the user must authorise use of it.
> * POST
> #### Headers
> 1. api_key            // Your Api Key
> 2. application_key    // Application Key for the required application
> 3. user_email         // email address of user you are requesting access for
> #### Success Response:
> * status => success
> * auth_link => A link for user to authorise
> #### Error Response:
> * status => failure
> * reason => a reason why the user autherisation can not be made

### 2. Create User login (/api/sessionlogin)    *
> * Once a user has accepted your authorisation request you must now generate a session key for each time they wish to use your application. This session key will then be valid for 1 hour.
> * The session key and application key are then used in the header for all subsequent API calls.
> * POST
> ### Headers
> 1. api_key            // Your Api Key
> 2. application_key    // Application Key for the required application
> 3. user_email         // email address of user you are requesting access for
> ### Success Response:
> * status => success
> * session_key => session key
> * session_expire_time => session expire time (unix timestamp)
> ### Error Response:
> * status => failure
> * reason => a reason why the user autherisation can not be made

### 3. Check User Session (/api/checksession)    *
> * Once a session has been created you can check the user deatils and expiry timestamp
> * POST
> ### Headers
> 1. application_key    //Application Key for the required application
> 2. session_key    //Session key for current user
> ### Success Response:
> * status => success
> * email => email address of session user account
> * session_expire_time => session expire time (unix timestamp)
> #### Error Response:
> * status => failure
> * reason => a reason why a the session could not be checked

### 4. Sending a document with signatures (/api/signature)    *
> * Send up to 12* documents to parties for signature, SecureCode SMS can be included where required. (Document limit is defined by your licence)
> * Tags can be placed for the positioning signatures, initials and other form fields
> * For more detailed information on the usage of Smart–Tags please [Click Here](https://portal.virtualsignature.com/documents/smarttags.php)
> * If no tags are supplied for a party then a signature tag will be positioned beneath the last occurence of text/images on the final page of each supplied document.
> * If there is not enough space to fit signatures below the content then a new blank page will be inserted. The same applies for if a witness party is included and a witness block tag has not been included in the document.
> * If the document does not require a printed signature/witness block then the "no_signatures" option must be set to true in the files information.
> * A Date stamp can also be placed on the document, this is not tied to a party and will print the completion date of the transaction. The stamp required for a date is {{date}}.
> * POST
> ### Data Params
<pre>
class DocumentWithSignatures
    {
        /// A subject for this transaction
        /// Default: N/A
        [Required]
        public string subject { get; set; }

        /// An optional message that will be sent to all recipients
        public string message { get; set; }

        /// An array for each party to be included, this contains the name, email address, phone number and country code A tag can be assigned to each party and for each tag that appears on the document a signature will be positioned here.
        public List<string> parties { get; set; }

        /// An array for each document to be included
        public List<string> documents { get; set; }

        /// If the sender is to be included as a signing party. When using selfsign via the API, the sender will sign on transaction send.
        /// Default: false
        public bool selfsign { get; set; }

        /// Whether to wait for a response or not
        /// Default: true
        public bool wait { get; set; }

        /// Send to parties in sequence (only applies for more than one party)
        public bool sequential { get; set; }

        /// Assign transaction completion rights to sender
        /// Default: false
        public bool signoff { get; set; }

        /// Custom URL to redirect a party to once they have completed a transaction
        public string redirect_url { get; set; }

        /// Method of witnessing (only applicable when witness included in transaction) Valid options are "inperson" or "distance"
        /// Default: inperson
        public string witnessing_type { get; set; }

        /// If all parties are completed upon transaction being sent, send notification emails to sender and recipient
        /// Default: true
        public bool notification_emails { get; set; }

        /// If all parties are completed upon transaction being sent, return completed file
        /// Default : false
        public bool return_completed { get; set; }
    }
</pre>
> ### Success Response (When wait set to true):
> * status => success
> * transaction =>
>    id => transaction id
>    transaction_ref => transaction reference
>    title => Transaction title
>    time => Transaction send time
>    parties =>
>        array of parties included in transaction
> ### Success Response (When wait set to false):
> * status => success
> * transaction_ref => transaction reference
> ### Error Response:
> * status => failure
> * reason => a reason why the transaction could not be sent
> #### Sample
<pre>
POST https://portal.virtualsignature.com/api/signature
{ 
    "subject":"Non Disclosure Agreement",
    "message":"Please Sign the document",
    "parties":
    {
        {
            "fname":"Michael",
            "sname":"Johnson",
            "email":"mike.johnson@sample.com",
            "sms":"09876543210","cc":"44"
        }
    },
    "documents":
     {
        {
            file:base64 encoded file,
            name:NDA,
            ext:pdf
        }
     },
    "selfsign":false,
    "wait":true
} 
</pre>

### 5. Create a link to add fields to a transaction (/api/editorlink)    *
> * Upload up to 12* documents and return a link (valid for 5 minutes) that will take you to the "Document Editor" screen to add fields if required then send the document or save as a template
> * POST
> ### Data Params
<pre>
    class RequestEditorLinkModel
    {
        /// 	An array for each file to be included, this contains the base64 encoded data of the file, the name of the file and the original extension of the file Permitted file types currently include pdf, doc and docx.
        public List<string> documents { get; set; }

        /// A subject for this transaction
        public string subject { get; set; }

        /// An optional message that will be sent to all recipients
        public string message { get; set; }

        /// An array for each party to be included, this can contain the name, email address, phone number and country code
        public List<string> parties { get; set; }

    }
</pre>
> ### Success Response:
> * status => success
> * URL => Link (active for 5 minutes)
> * valid_until => time link expires
> * editor_link_id => id used to retrieve transaction id once sent
> ### Error Response:
> * status => failure
> * reason => a reason why the link could not be created
> ### Sample
<pre>
POST https://portal.virtualsignature.com/api/editorlink
{
    "documents":
    {
        {
            file:base64 encoded file,name:NDA,ext:pdf
        }
    }
}
</pre>

### 6. Retrieve transaction ID from editor link ID (/api/editorlinktransaction)   *
> * Use a returned editor link id to retrieve a transaction id.
> * POST
> ### Success Response:
> * status => success
> * transaction_id => 1234
> * transaction_ref => ABCDEF123456
> ### Error Response:
> * status => failure
> * reason => a reason why the transaction id could not be returned
> ### Sample
<pre>
POST https://portal.virtualsignature.com/api/editorlinktransaction
{
    "editor_link_id":1234
}
</pre>

### 7. Get the status of a transaction status that has been sent with the wait flag set to false (/api/getprocessingstatus)      *
> * Return current status, status could be success, processing or failure
> * POST
> ### Success Response:
> * Please see Success response for when wait set to true
> ### Error Response:
> * status => failure
> * reason => a reason why the transaction id could not be returned
> ### Sample
<pre>
POST https://portal.virtualsignature.com/api/getprocessingstatus
{
    "transaction_ref":"ABCDEF123456"
}
</pre>

# Parties    **
### 8. Create party instance prior to sending a transaction (/api/createparty)    *
> * Create an instance of a party before sending a transaction. This is only required when using the embeded signature block functionality. The first name, surname and email address of the party can be supplied to prefill the inputs in the embeded block.
> * POST
> ### Data Params
[Party](///)
> ### Success Response:
> * status => success
> * party_instance_id => 12345
> ### Error Response:
> * status => failure
> * reason => a reason why the party instance could not be created
> ### Sample
<pre>
POST https://portal.virtualsignature.com/api/createparty
{
    "party_instance_id":12345
}
</pre>
# Documents    **
### 9. Retrieve status and log for a transaction (/api/gettransactionlog)    *
> * Get status detailed log information for a given transaction
> * POST
> ### Data Params
> * Either a transaction id or transaction reference is required
> ### Success Response:
> * status => success
> * transaction_log =>
> * transaction_id => ID of transaction
> * title => Transaction title
> * status => Current status
> * last_update => Last update date/time
> * documents => Array of any documents included
> * parties => Array of each party including status and last update
> * action_log => Array of actions on transaction
> ### Error Response:
> * status => failure
> * reason => a reason why the transaction data could not be retrieved
> ### Sample
<pre>
POST https://portal.virtualsignature.com/api/gettransactionlog
{
    "transaction_ref":ABCDEF123456
}
</pre>

### 10. Retrieve a list of pending transactions (/api/getpending)    *
> * Retrieve a list of your pending transactions with data including status and last update.
> * If applicable Failure status information is also returned for transactions sent with the wait flag set to "false". Failure information is only available for 3 days after the transaction was sent.
> * A limit of 5000 records can be retrieved per request.
> * POST
> ### Data Params
<pre>
    class GetPendingModel
    {
        /// Start of optional date range in format dd/mm/yyyy or UNIX timestamp filtered by last update
        public DateTime date_from { get; set; }

        /// End of optional date range in format dd/mm/yyyy or UNIX timestamp filtered by last update
        public DateTime date_to { get; set; }

        /// Retrieve data for all users in company (only available for admin level users)
        /// Default: false
        public bool all_users { get; set; }
    }
</pre>
> ### Success Response:
> * status => success
> * transactions =>
> * pending =>array of pending mail data
> ### Error Response:
> * status => failure
> * reason => a reason why the pending transaction data could not be retrieved
> ### Sample
<pre>
POST https://portal.virtualsignature.com/api/getpending
{
    "date_from":20/02/2019,
    "date_to":28/02/2019
}
</pre>
### 11. Retrieve a list of completed transactions (/api/getcompleted)    *
> * Retrieve a list of your completed transactions with data including status and last update
> * A limit of 5000 records can be retrieved per request.
> * POST
> ### Data Params
<pre>
    class GetPendingModel
    {
        /// Start of optional date range in format dd/mm/yyyy or UNIX timestamp filtered by last update
        public DateTime date_from { get; set; }

        /// End of optional date range in format dd/mm/yyyy or UNIX timestamp filtered by last update
        public DateTime date_to { get; set; }

        /// Retrieve data for all users in company (only available for admin level users)
        /// Default: false
        public bool all_users { get; set; }
    }
</pre>
> ### Success Response:
> * status => success
> * transactions =>
> * completed =>array of completed mail data
> ### Error Response:
> * status => failure
> * reason => a reason why the completed transaction data could not be retrieved
> ### Sample
<pre>
POST https://portal.virtualsignature.com/api/getpending
{
    "date_from":20/02/2019,
    "date_to":28/02/2019
}
</pre>

### 12. Retrieve completed transaction files (/api/gettransactionfile)    *
> Get the completed PDFs for a given transaction (any attachments are also included)
> * POST
> ### Data Params
> * Either a transaction id or transaction reference is required
> ### Success Response:
> * status => success
> * files => array of files
> * file => base64 encoded pdf file
> * name => file name
> * ext => file extension
> ### Error Response:
> * status => failure
> * reason => a reason why the transaction file could not be retrieved
> ### Sample
<pre>
POST https://portal.virtualsignature.com/api/gettransactionfile
{
    "transaction_ref":ABCDEF123456
}
</pre>

### 13. Retrieve completed audit log (/api/getauditfile)    *
> * Get the completed audit log PDF
> * POST
> ### Data Params
> * Either a transaction id or transaction reference is required
> ### Success Response:
> * status => success
> * file => base64 encoded pdf file
> ### Error Response:
> * status => failure
> * reason => a reason why the audit file could not be retrieved
> ### Sample
<pre>
POST https://portal.virtualsignature.com/api/gettransactionfile
{
    "transaction_ref":ABCDEF123456
}
</pre>

### 14. Cancel a transaction (/api/canceltransaction)    *
> Cancel a given transaction
> POST
> ### Data Params
> * Either a transaction id or transaction reference is required
<pre>
    class CancelTransactionModel
    {
        /// The transaction ID
        public int trans_id { get; set; }

        /// The transaction reference
        public string transaction_ref { get; set; }

        /// If set to false the cancellation emails will not be sent to parties
        public bool notifications { get; set; }
    }
</pre>
> ### Success Response:
> * status => success
> ### Error Response:
> * status => failure
> * reason => a reason why the transaction could not be cancelled
> ### Sample
<pre>
POST https://portal.virtualsignature.com/api/canceltransaction
{
    "transaction_ref":ABCDEF123456
}
</pre>

### 15. Resend Transaction Emails (/api/resendtransactionemails)    *
> * Resend the transaction emails to parties for a given transaction, if party is not specified emails are resent to all parties
> * POST
> ### Success Response:
> * status => success
> ### Error Response:
> * status => failure
> * reason => a reason why the transaction emails could not be sent
<pre>
POST https://portal.virtualsignature.com/api/resendtransactionemails
{
    "transaction_ref":ABCDEF123456
}
</pre>

### 16. Retrieve queries made on a transastion (/api/getqueries)      *
> * Get query information for a given transaction
> POST 
> ### Data Params
> * Either a transaction id or transaction reference is required
<pre>
        /// The transaction ID
        public int trans_id { get; set; }

        /// The transaction reference
        public string transaction_ref { get; set; }
</pre>
> ### Success Response:
> * status => success
> * queries => array of queries made on transaction
> * id => unique id of query
> * email => email address of party making query
> * time => time query was made
> * message => query message
> ### Error Response:
> * status => failure
> * reason => a reason why the query data could not be retrieved

### 17. Purge files for a completed/cancelled transaction (/api/purgetransaction)    *
> * Remove files from server for given transaction. Transaction must have been completed or cancelled. (All files are purged after 90 days by default)
> * POST
> ### Data Params
> * Either a transaction id or transaction reference is required
<pre>
        /// The transaction ID
        public int trans_id { get; set; }

        /// The transaction reference
        public string transaction_ref { get; set; }
</pre>
> ### Success Response:
> * status => success
> ### Error Response:
> * status => failure
> * reason => a reason why the transaction could not be purged
> ### Sample
<pre>
POST https://portal.virtualsignature.com/api/purgetransaction
{
    "transaction_ref":ABCDEF123456
}
</pre>

### 18. Reassign transaction signoff (/api/reassigntransactionsignoff)    *
> * When transaction is awaiting completion sign–off from sender assign another person sign–off rights.
> * Transaction must have been set for sender completion rights and be completed by all parties.
> * POST
> Data Params
> * Either a transaction id or transaction reference is required
<pre>
    class reassigntransactionsignoffModel
    {
        /// The transaction ID
        public int trans_id { get; set; }

        /// The transaction reference
        public string transaction_ref { get; set; }

        /// First name of person sign– rights are to be assigned to.
        [Required]
        public string fname { get; set; }

        /// Surname of person sign– rights are to be assigned to.
        [Required]
        public string sname { get; set; }

        /// Email address of person sign– rights are to be assigned to.
        [Required]
        public string email { get; set; }
    }
</pre>
> ### Success Response:
> * status => success
> ### Error Response:
> * status => failure
> * reason => a reason why the assignment could not be made.
> ### Sample 
<pre>
POST https://portal.virtualsignature.com/api/reassigntransactionsignoff
{
    "transaction_ref":"ABCDEF123456",
    "fname":"John",
    "sname":"Smith",
    "email":"john.smith@example.com"
}
</pre>


### 19. Get a list of templates (/api/gettemplates)   *
> * List of transactions stored in your template library that can be sent for eSignature
> * POST
> ### Success Response:
> * status => success
> * templates => array of items stored in library
>       template id =>
>       title =>template title
>       date_added =>date/time added to library
>       template_id => unique template id
>       documents => array of documents
>           names =>name of document
>           pages =>document page count
> ### Error Response:
> * status => failure
> * reason => a reason why the template list could not be retrieved
> ### Sample 
> * POST https://portal.virtualsignature.com/api/gettemplates

### 20. Send a template from your library (/api/signature)   *
> * Select a template from your library using a library ID
> * POST
>Data Params
<pre>
   class Template
    {
        /// <summary>
        /// A subject for this transaction
        /// Default: N/A
        /// </summary>
        [Required]
        public string subject { get; set; }

        /// <summary>
        /// An optional message that will be sent to all recipients
        /// </summary>
        public string message { get; set; }

        /// <summary>
        /// An array for each party to be included, this contains the name, email address, phone number and country code A tag can be assigned to each party and for each tag that appears on the document a signature will be positioned here.
        /// </summary>
        public List<string> parties { get; set; }

        /// <summary>
        /// An array for each document to be included
        /// </summary>
        public List<string> documents { get; set; }
    }
</pre>
> ### Success Response:
> * status => success
> * transaction =>
>      id => transaction id
>      title => Transaction title
>      time => Transaction send time
>      parties =>
>          array of parties included in transaction
> ### Error Response:
> * status => failure
> * reason => a reason why the template could not be sent
> ## Sample 
<pre>
POST https://portal.virtualsignature.com/api/signature
{
    "message":"Please Sign the document",
    "documents":{"template_id":123456},
    "parties":
    {
        {
            "fname":"Michael",
            "sname":"Johnson",
            "email":"mike.johnson@sample.com",
            "sms":"09876543210",
            "cc":"44"
        }
    }
}
</pre>

### 21. Remove a template from your library (/api/removetemplate)   *
> * Remove a template from your library that you on longer require.
> * POST
> ### Data Params
> /// ID of the template to be removed from your library (Required)
> int  template_id 
> #### Success Response:
> * status => success
> #### Error Response:
> * status => failure
> * reason => a reason why the template could not be removed
> ### Sample 
<pre>
POST https://portal.virtualsignature.com/api/removetemplate
{
    "trans_id":123456
}
</pre>

### 22. Retrieve a list of sub users on your account (/api/getsubusers)    *
> * View a list of Sub Users on your account along with the status and last account usage.
> * POST
> ### Success Response:
> * status => success
> * users => array of account users
> ### Error Response:
> * status => failure
> * reason => a reason why the sub user list could not be retrieved
> ### Sample
> POST https://portal.virtualsignature.com/api/getsubusers

### 23. Send an invite to a new sub user (/api/invitesubuser)   *
> * Invite a new sub user onto your account (providing you have enough spaces in your licence)
> * POST
> ### Data Params
> /// The email address of the new sub user being invited
> string new_invite 
> ### Success Response:
> * status => success
> ### Error Response:
> * status => failure
> * reason => a reason why the invite could not be sent
> ### Sample
<pre>
POST https://portal.virtualsignature.com/api/invitesubuser
{ 
    "new_invite":"new.user@sample.com" 
}
</pre>

### 24. Retrieve a list of availble HTML Forms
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