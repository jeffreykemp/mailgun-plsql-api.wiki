## PROCEDURE init ##

Initialise your mailgun settings (optional - the alternative is you can put the values directly in the package body). All parameters are optional.

* **p_public_api_key**
* **p_private_api_key**
* **p_my_domain**
* **p_api_url**

**Sample**: set up a session
```
begin
  mailgun_pkg.init
    (p_public_api_key  => '...your mailgun public API key...'
    ,p_private_api_key => '...your mailgun private API key...'
    ,p_my_domain       => 'mydomain.com'
    );
end;
```

**Sample**: set up a session (reverse proxy)
```
begin
  mailgun_pkg.init
    (p_public_api_key  => '...your mailgun public API key...'
    ,p_private_api_key => '...your mailgun private API key...'
    ,p_my_domain       => 'mydomain.com'
    ,p_api_url         => 'http://api.mydomain.com/mailgun/v3/'
    );
end;
```

## FUNCTION email_is_valid ##

Validate an email address (function wrapper). Parameters are:

* **p_address** - (required) email address to validate

Returns true if address appears to be valid.

**Requires**: Mailgun Public API Key, Mailgun API URL

**Sample**: expected output: "email is valid"
```
begin
  if mailgun_pkg.email_is_valid('chunkylover53@aol.com') then
    dbms_output.put_line('email is valid');
  else
    dbms_output.put_line('email is invalid');
  end if;
end;
```

## PROCEDURE validate_email ##

Validate an email address (procedure version). Parameters are:

* **p_address** - (required) email address to validate
* **p_is_valid** - (OUT) true if the email address appears to be valid
* **p_suggestion** - (OUT) suggested correction for email address (may or may not be provided, regardless of whether is_valid is true or false)

**Requires**: Mailgun Public API Key, Mailgun API URL

**Sample**: determine whether an email address is valid; get suggestion if available
Expected output: email is invalid; suggested "chunkylover53@aol.com"
```
declare
  is_valid   boolean;
  suggestion varchar2(512);
begin
  mailgun_pkg.validate_email
    (p_address    => 'chunkylover53@aol'
    ,p_is_valid   => is_valid
    ,p_suggestion => suggestion);
  if is_valid then
    dbms_output.put_line('email is valid');
  else
    dbms_output.put_line('email is invalid');
  end if;
  if suggestion is not null then
    dbms_output.put_line('suggested: ' || suggestion);
  end if;
end;
```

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

**Requires**: Mailgun Private API Key, Mailgun API URL, your Mailgun Domain

**Sample**: send a simple email
```
begin
  mailgun_pkg.send_email
    (p_from_email => 'Mr Sender <sender@host.com>'
    ,p_to_email   => 'Ms Recipient <recipient@example.com>'
    ,p_subject    => 'test subject ' || to_char(systimestamp,'DD/MM/YYYY HH24:MI:SS.FF')
    ,p_message    => 'Test Email Body'
    );
end;
```

**Sample**: send an email using all the options, including adding an unsubscribe link
```
begin
  mailgun_pkg.send_email
    (p_from_name  => 'Mr Sender'
    ,p_from_email => 'sender@host.com'
    ,p_reply_to   => 'reply@host.com'
    ,p_to_name    => 'Mr Recipient'
    ,p_to_email   => 'recipient@example.com'
    ,p_cc         => 'Mrs CC <cc@example.com>'
    ,p_bcc        => 'Ms BCC <bcc@example.com>'
    ,p_subject    => 'test subject ' || to_char(systimestamp,'DD/MM/YYYY HH24:MI:SS.FF')
    ,p_message    => '<html><body><strong>Test Email Body</strong>'
                  || '<p>'
                  || '<a href="' || mailgun_pkg.unsubscribe_link_tag || '">Unsubscribe</a>'
                  || '</body></html>'
    ,p_tag        => 'testtag2'
    );
end;
```

Refer to the send_xx and attach procedures (below) for more samples.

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