## PROCEDURE init ##

WARNING: **DEPRECATED** - this procedure will be removed in the next release.

Initialise your mailgun settings. Parameters not included or passed `null` are left unchanged.

* **p_public_api_key** -- required for validating email addresses
* **p_private_api_key** -- required for sending emails
* **p_my_domain** -- required for sending emails
* **p_api_url** - use this to change the endpoint (e.g. if you are using a reverse proxy)
* **p_wallet_path** - required if default https endpoint is used
* **p_wallet_password** - required if default https endpoint is used

**Sample**: set up a session
```
begin
  mailgun_pkg.init
    (p_public_api_key  => '...your mailgun public API key...'
    ,p_private_api_key => '...your mailgun private API key...'
    ,p_my_domain       => 'mydomain.com'
    ,p_wallet_path     => 'file:/oracle/wallets/test_wallet'
    ,p_wallet_password => 'secret'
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
* **p_to_email** - (required if no recipients already added) email address of recipient(s); don't set this if you have set up recipients using the send_xx procedures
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
    (p_from_email => 'Mr Sender <sender@example.com>'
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
    ,p_from_email => 'sender@example.com'
    ,p_reply_to   => 'reply@example.com'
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

**Samples**
```
begin
  mailgun_pkg.send_to('Mr Recipient <recipient1@example.com>');

  mailgun_pkg.send_to
    (p_email      => 'bob.jones@example.com'
    ,p_first_name => 'Bob'
    ,p_last_name  => 'Jones'
    ,p_id         => 'id123');

  mailgun_pkg.send_to
    (p_email   => 'jane.doe@example.com'
    ,p_name    => 'Jane Doe'
    ,p_send_by => 'cc');

  mailgun_pkg.send_email
    (p_from_email => 'Mr Sender <sender@example.com>'
    ,p_subject    => 'test subject'
    ,p_message    => 'Hi %recipient.first_name%,'
                  || '<p>'
                  || 'This is the email body.'
                  || '<p>'
                  || 'This email was sent to %recipient.name%.'
                  || '<br>'
                  || 'Reference: %recipient.id%'
                  || '<p><a href="%unsubscribe_url%">Unsubscribe</a>'
    );
exception
  when others then
    mailgun_pkg.reset; -- clear any recipients from memory
    raise;
end;
```

## PROCEDURE send_cc ##

Add a recipient to the "CC" (Carbon Copy) list. Call this BEFORE send_email. Parameters:

* **p_email** - (required) email address or email spec (e.g. `Bob Jones <bob.jones@example.com>`)
* **p_name** - (optional) Full name of recipient
* **p_first_name** - (optional) First / given name
* **p_last_name** - (optional) Last / surname
* **p_id** - (optional) ID or other reference useful to your system

**Sample**
```
begin
  mailgun_pkg.send_cc('The Manager <manager@example.com>');
  mailgun_pkg.send_email(...);
end;
```

## PROCEDURE send_bcc ##

Add a recipient to the "BCC" (Blind Carbon Copy) list. Call this BEFORE send_email. Parameters:

* **p_email** - (required) email address or email spec (e.g. `Bob Jones <bob.jones@example.com>`)
* **p_name** - (optional) Full name of recipient
* **p_first_name** - (optional) First / given name
* **p_last_name** - (optional) Last / surname
* **p_id** - (optional) ID or other reference useful to your system

**Sample**
```
begin
  mailgun_pkg.send_bcc('The Boss <ceo@example.com>');
  mailgun_pkg.send_email(...);
end;
```

## PROCEDURE attach ##

Call this BEFORE send_email to add an attachment or inline image. Multiple attachments may be added. If inline is true, you can include the image in the email message by:
```
<img src="cid:myfilename.jpg">
```

* **p_file_content** - (required) CLOB or BLOB data (overloaded)
* **p_file_name** - (required) File name
* **p_content_type** - (required) MIME content type, e.g. `image/png`
* **p_inline** - (optional, defaults to FALSE) - set to TRUE to send an inline image

**Sample**
```
-- send an email with some attachments
declare
  clob_content clob;
  blob_content blob;
begin

  -- generate a largish text file
  dbms_lob.createtemporary(clob_content,false);
  clob_content := lpad('x', 32767, 'x');
  dbms_lob.writeappend(clob_content, 32767, lpad('y',32767,'y'));
  dbms_lob.writeappend(clob_content, 3, 'EOF');
  dbms_output.put_line('file size=' || dbms_lob.getlength(clob_content));

  -- load a binary file
  -- source: https://github.com/mortenbra/alexandria-plsql-utils/blob/master/ora/file_util_pkg.pkb
  blob_content := alex.file_util_pkg.get_blob_from_file
    (p_directory_name => 'MY_DIRECTORY'
    ,p_file_name      => 'myimage.jpg');

  mailgun_pkg.attach
    (p_file_content => 'this is my file contents'
    ,p_file_name    => 'myfilesmall.txt'
    ,p_content_type => 'text/plain');

  mailgun_pkg.attach
    (p_file_content => clob_content
    ,p_file_name    => 'myfilelarge.txt'
    ,p_content_type => 'text/plain');

  mailgun_pkg.attach
    (p_file_content => blob_content
    ,p_file_name    => 'myimage.jpg'
    ,p_content_type => 'image/jpg'
    ,p_inline       => true);

  mailgun_pkg.send_email
    (p_from_email => 'Mr Sender <sender@example.com>'
    ,p_to_email   => 'Mrs Recipient <recipient@example.com>'
    ,p_subject    => 'test subject ' || to_char(systimestamp,'DD/MM/YYYY HH24:MI:SS.FF')
    ,p_message    => '<html><body><strong>Test Email Body</strong>'
                  || '<p>'
                  || 'There should be 2 attachments and an image below.'
                  || '<p>'
                  || '<img src="cid:myimage.jpg">'
                  || '</body></html>'
    );

exception
  when others then
    mailgun_pkg.reset; -- clear any attachments from memory
    raise;
end;
```

## FUNCTION last_response ##

WARNING: **DEPRECATED** - this function will be removed in the next release.

Returns the response text from the mailgun server for the most recent successful call (expected to be in json format)

**Sample**
```
begin
  mailgun_pkg.send_email(...);
  dbms_output.put_line(mailgun_pkg.last_response);
end;
```

## PROCEDURE reset ##

Call this to clear any recipients and attachments (note: send_email does this for you) e.g. if your proc raises an exception before it can send the email. No parameters.

**Sample**
```
begin
  mailgun_pkg. etc.
exception
  when others then
    mailgun_pkg.reset;
    raise;
end;
```

## PROCEDURE verbose ##

Set verbose option on/off; if set on, all data sent to/from mailgun server will be written to the debug log.

Turn verbose mode on:
```
mailgun_pkg.verbose;
```

Turn verbose mode off:
```
mailgun_pkg.verbose(false);
```

## Substitution Strings ##

You can use the following constants to insert these substitution strings in your email subject or message. These are interpreted by Mailgun.

````
mailgun_pkg.unsubscribe_link_all = %unsubscribe_url%
mailgun_pkg.unsubscribe_link_tag = %tag_unsubscribe_url%
mailgun_pkg.recipient_name       = %recipient.name%
mailgun_pkg.recipient_first_name = %recipient.first_name%
mailgun_pkg.recipient_last_name  = %recipient.last_name%
mailgun_pkg.recipient_id         = %recipient.id%
mailgun_pkg.recipient_email      = %recipient.email%
````