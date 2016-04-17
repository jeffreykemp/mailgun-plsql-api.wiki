## PREREQUISITES ##

* Oracle Database 11gR2 or later
* Oracle Application Express 5.0 or later (just for the apex packages)

*(some modification of the code may be required to run this on earlier versions, but it should be feasible)*

## STEP 1: Get your Mailgun account ##

  [Sign up here.](https://mailgun.com/signup)

## STEP 2: Set up schema ##
  
  You can install the API in any schema that has the following grants:

```
    grant create procedure to myschema;
    grant execute on apex_util to myschema;
    grant execute on apex_json to myschema;
    grant execute on utl_http to myschema;
    grant execute on apex_debug_message to myschema;
    grant execute on dbms_output to myschema;
```

## STEP 3: Set up https connectivity to Mailgun server ##

Your Oracle database server needs to be able to connect to the Mailgun API via Secure HTTP. There are two methods I can suggest to do this:

1. Oracle wallet
2. Reverse proxy

### Method 1: Oracle Wallet ###

  1. Create Network ACL for https://api.mailgun.net (see example below)
  2. Add the mailgun https certificate to your Oracle wallet

**NETWORK ACL example (method 1)**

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
  
### Method 2: Reverse Proxy ###

  1. Set up a reverse proxy on your server to https://api.mailgun.net (see apache example below)
  2. Create Network ACL for http://api.mydomain.com (see example below)
  3. (optional) Edit the `g_api_url` value in the package body

> Note: I've used api.mydomain.com in this example, but you could choose anything as long as you've set up the DNS to point to your server.

**Reverse proxy example for Apache**

```
<VirtualHost *:80>
  ServerName api.mydomain.com
  SSLProxyEngine on
  ProxyPass /mailgun https://api.mailgun.net
  ProxyPassReverse /mailgun https://api.mailgun.net
  ProxyRequests Off
</VirtualHost>
```

**NETWORK ACL example (method 2)**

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
      host        => 'api.mydomain.com', 
      lower_port  => 80);
    commit;
  end;
  /
```
Using the above example, I would then update the package constant API Base URL (note that it's now http, not https):
```
g_api_url varchar2(200) := 'http://api.mydomain.com/mailgun/v3/';
```
Alternatively, call `mailgun_pkg.init(p_api_url=>'http://api.mydomain.com/mailgun/v3/');` at the start of a session.

## STEP 4: Install the API ##

Download the [latest release](https://github.com/jeffreykemp/mailgun-plsql-api/releases/latest).

OPTIONAL: Edit **mailgun_pkg.pkb** (package body) to insert the following information from your Mailgun account:
```
g_public_api_key  varchar2(200) := '...your mailgun public API key...';
g_private_api_key varchar2(200) := '...your mailgun private API key...';
g_my_domain       varchar2(200) := 'mydomain.com';
```

> WARNING: Make sure to secure this code so that your Private API Key remains secret. For example, instead of inserting the key literally in the code, call a function that retrieves it from some kind of key store on your server. How you do this is up to you.

Run the following scripts to create the package in your schema:

```
@mailgun_pkg.pks
@mailgun_pkg.pkb
```

## STEP 5: Test the API ##

You may adapt and use the supplied [test script](https://github.com/jeffreykemp/mailgun-plsql-api/blob/master/test_mailgun.sql) if you wish.