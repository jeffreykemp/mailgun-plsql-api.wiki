## PROCEDURE validate_email ##

Validate an email address (procedure version). Parameters are:

* **address** - (required) email address to validate
* **is_valid** - (OUT) true if the email address appears to be valid
* **suggestion** - (OUT) suggested correction for email address (may or may not be provided, regardless of whether is_valid is true or false)

## FUNCTION email_is_valid ##

Validate an email address (function wrapper). Parameters are:

* **address** - (required) email address to validate

Returns true if address appears to be valid.

## PROCEDURE send_email ##

Sends an email. To add any attachments, call the attach procedures before calling this. Parameters are:

* **p_from_name** - (optional) name of sender
* **p_from_email** - (required) email address of sender
* **p_reply_to** - (optional) email address for Reply To
* **p_to_name** - (optional) name of recipient
* **p_to_email** - (required) email address of recipient(s)
* **p_cc** - (optional) email address(es) to CC (carbon copy) the email to
* **p_bcc** - (optional) email address(es) to BCC (blind carbon copy) the email to
* **p_subject** - (required) subject line
* **p_message** - (required) message body - html allowed
* **p_tag** - (optional) tag for this message (useful for topic-specific unsubscribe functionality)

The recipient parameters (p_to_email, p_cc, p_bcc) can also accept lists of "name <email>", e.g. `Bob <bob@host.com>, Jane <jane@host.com>`. In this case, you would not set p_to_name.

## PROCEDURE attach ##

Call this BEFORE send_email to add an attachment or inline image. Multiple attachments may be added. If inline is true, you can include the image in the email message by:
```
<img src="cid:myfilename.jpg">
```

**Method signature 1 - BLOB**

* **p_file_content** - BLOB data
* **p_file_name** - File name
* **p_content_type** - MIME content type, e.g. `image/png`
* **p_inline** - (optional, defaults to FALSE) - set to TRUE to send an inline image

**Method signature 2 - CLOB**

* **p_file_content** - CLOB data
* **p_file_name** - File name
* **p_content_type** - MIME content type, e.g. 'text/plain'

## PROCEDURE reset ##

Call this to clear any attachments (note: send_email does this for you) e.g. if your proc raises an exception before it can send the email. No parameters.