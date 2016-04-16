## PREREQUISITES ##
  
  * Grants to Oracle / Apex packages:
  
```
    grant execute on apex_util to myschema;
    grant execute on apex_json to myschema;
    grant execute on utl_http to myschema;
    grant execute on apex_debug_message to myschema;
    grant execute on dbms_output to myschema;
```

  * Mailgun account - [sign up here](https://mailgun.com/signup)
  
## INSTALLATION ##

Your Oracle database server needs to be able to connect to the Mailgun API via Secure HTTP. There are two methods I can suggest to do this:

1. Oracle wallet
2. Reverse proxy

### Method 1 ###

  1. Create Network ACL for https://api.mailgun.net
  2. Add the mailgun https certificate to your Oracle wallet
  
### Method 2 ###

  1. Set up a reverse proxy on your server to https://api.mailgun.net
  2. Create Network ACL for http://yourserver
  3. Edit the MAILGUN_API_URL value in the package body
  
### NETWORK ACL example ###

```
  begin
    dbms_network_acl_admin.create_acl (
      acl          => 'mailgun.xml', 
      description  => 'Mailgun API',
      principal    => 'yourschema', -- put your schema here
      is_grant     => true, 
      privilege    => 'connect');
    dbms_network_acl_admin.assign_acl (
      acl         => 'mailgun.xml',
      host        => 'api.mailgun.net', 
      lower_port  => 443);
    commit;
  end;
  /
```

## SAMPLE CODE ##

Refer to this script for sample calls to validate email addresses and send emails.

## API REFERENCE ##

Refer to the [API Documentation]().

## Useful Links ##

* [Mailgun](https://mailgun.com)
* [Mailgun API Documentation](https://documentation.mailgun.com)