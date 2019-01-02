Welcome to the vmail wiki!

Please start filling this wiki in with useful content, e.g.

* troubleshooting help on a particular platform
* customization tips for different workflows
* whatever else might be useful

## How to use Vmail with another IMAP server and SMTP server

Set the following fields in your `.vmailrc`:

    server:
    port:
    smtp_server: 
    smtp_port: 
    smtp_domain: 

### [bovine3dom](https://github.com/bovine3dom) [reports](https://github.com/danchoi/vmail/issues/157) that Outlook requires an additional field:

    authentication: login


## Other Tips

* [[How to use elinks to display HTML parts of emails]]
* [[How to use vmail with multiple Gmail accounts]]
* [[How to use vmail behind a firewall that blocks IMAP]]
* [[How to use vmail with 2-step protected gmail account]]
* [[Command Cheat Sheet]]
* [[Simple Auto Update Without VIM Clientserver]]