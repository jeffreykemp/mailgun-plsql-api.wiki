## PROCEDURE init ##

Initialise your mailgun settings (optional - the alternative is you can put the values directly in the package body). All parameters are optional.

* **p_public_api_key**
* **p_private_api_key**
* **p_my_domain**
* **p_api_url**

## FUNCTION email_is_valid ##

Validate an email address (function wrapper). Parameters are:

* **p_address** - (required) email address to validate

Returns true if address appears to be valid.

## PROCEDURE validate_email ##

Validate an email address (procedure version). Parameters are:

* **p_address** - (required) email address to validate
* **p_is_valid** - (OUT) true if the email address appears to be valid
* **p_suggestion** - (OUT) suggested correction for email address (may or may not be provided, regardless of whether is_valid is true or false)

## PROCEDURE send_email ##

Sends an email. To add any attachments, call the attach procedures before calling this. Parameters are:

* **p_from_name** - (optional) name of sender
* **p_from_email** - (required) email address of sender
* **p_reply_to** - (optional) email address for Reply To
* **p_to_name** - (optional) name of recipient
* **p_to_email** - (required if no recipients already added) email address of recipient(s)
* **p_cc** - (optional) email address(es) to CC (carbon copy) the email to
* **p_bcc** - (optional) email address(es) to BCC (blind carbon copy) the email to
* **p_subject** - (required) subject line
* **p_message** - (required) message body - html allowed
* **p_tag** - (optional) tag for this message (useful for topic-specific unsubscribe functionality)

The recipient parameters (p_to_email, p_cc, p_bcc) can also accept lists of "name <email>", e.g. `Bob <bob@host.com>, Jane <jane@host.com>`. In this case, you would not set p_to_name.

## PROCEDURE send_to ##

Add a recipient to the "To" list. Call this BEFORE send_email. Parameters:

* **p_email** - (required) email address or email spec (e.g. `Bob Jones <bob.jones@example.com>`)
* **p_name** - (optional) Full name of recipient
* **p_first_name** - (optional) First / given name
* **p_last_name** - (optional) Last / surname
* **p_id** - (optional) ID or other reference useful to your system
* **p_send_by** - (optional) set to `'cc'` or `'bcc'` to override the send method (otherwise, call send_cc or send_bcc)

## PROCEDURE send_cc ##

Add a recipient to the "CC" (Carbon Copy) list. Call this BEFORE send_email. Parameters:

* **p_email** - (required) email address or email spec (e.g. `Bob Jones <bob.jones@example.com>`)
* **p_name** - (optional) Full name of recipient
* **p_first_name** - (optional) First / given name
* **p_last_name** - (optional) Last / surname
* **p_id** - (optional) ID or other reference useful to your system

## PROCEDURE send_bcc ##

Add a recipient to the "BCC" (Blind Carbon Copy) list. Call this BEFORE send_email. Parameters:

* **p_email** - (required) email address or email spec (e.g. `Bob Jones <bob.jones@example.com>`)
* **p_name** - (optional) Full name of recipient
* **p_first_name** - (optional) First / given name
* **p_last_name** - (optional) Last / surname
* **p_id** - (optional) ID or other reference useful to your system

## PROCEDURE attach ##

Call this BEFORE send_email to add an attachment or inline image. Multiple attachments may be added. If inline is true, you can include the image in the email message by:
```
<img src="cid:myfilename.jpg">
```

* **p_file_content** - CLOB or BLOB data (overloaded)
* **p_file_name** - File name
* **p_content_type** - MIME content type, e.g. `image/png`
* **p_inline** - (optional, defaults to FALSE) - set to TRUE to send an inline image

## PROCEDURE reset ##

Call this to clear any recipients and attachments (note: send_email does this for you) e.g. if your proc raises an exception before it can send the email. No parameters.

## Substitution Strings ##

You can use the following constants to insert these substitution strings in your email subject or message. These are interpreted by Mailgun.

````
mailgun_pkg.unsubscribe_link_all = '%unsubscribe_url%';
mailgun_pkg.unsubscribe_link_tag = '%tag_unsubscribe_url%';
mailgun_pkg.recipient_name       = '%recipient.name%';
mailgun_pkg.recipient_first_name = '%recipient.first_name%';
mailgun_pkg.recipient_last_name  = '%recipient.last_name%';
mailgun_pkg.recipient_id         = '%recipient.id%';
````