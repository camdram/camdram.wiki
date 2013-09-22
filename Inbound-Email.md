This is intended as an overview of how everything email-related works on Camdram.  It is aimed at the technically-minded reader, familiar with Camdram and with linux, but who doesn't know any specifics about how electronic mail works.  

_NOTE: Camdram's current host server is named 'antigone'._

# High-level summary

1. Email hits antigone: handled by postfix MTA.
2. Email for webteam@camdram.net: forwarded to personal (non-Camdram) email addresses.
3. Email for websupport@camdram.net: forwarded to procmail MDA.
4. Email hits procmail: spam deleted and everything else passed to PHP.
5. PHP scripts do some sanitisation and parsing, write the message components to database, and send notification emails.

The rest of this page just goes into more detail on each step above.

# Initial email routing

Email for the @camdram.net domain is all handled on antigone itself: that is, DNS passes email for the domain to antigone.  Antigone runs a common program called [postfix][1] to handle email initially.  Postfix exists to pass email messages around: it's a digital sorting office.

[1]: http://en.wikipedia.org/wiki/Postfix_(software)

Camdram uses postfix's "[virtual alias table][2]" feature to determine what happens to emails.  The key to this is a textfile: 

    /etc/postfix/virtual  

The `virtual` textfile is essentially a list of rules: "When the email's `to:` address is X, do Y with it."

[2]: http://www.postfix.org/virtual.5.html

For example, one line in `virtual` might be: 

    bob@camdram.net bob@gmail.com

This would redirect any email sent to bob@camdram.net, passing it on to bob@gmail.com.

Making changes to email routing is essentially a case of editing `virtual` with your favourite text editor, then telling postfix to use the new rules by running the following command (as root):

    postmap /etc/postfix/virtual

## What email routing happens for Camdram?

At the time of writing, this is what happens:

1. For each Camdram admin, email sent to forename.surname@camdram.net is passed to their personal email accounts.  (No personal mailboxes are maintained on antigone.)
2. Email sent to webteam@camdram.net is passed to all the forename.surname@camdram.net addresses.
3. Email sent to "retired" Camdram admins, or to alumni@ or webmaster@, is passed to webteam@camdram.net.
4. Email sent to admin@camdram.net is passed solely to Alex B, who manages Camdram's hosting, DNS records etc.
5. Email sent to either websupport@camdram.net or support@camdram.net is passed to the local user account 'camdram' on antigone for processing into Camdram's web-based support ticket system.  Less importantly, it is also passed to a Gmail account, for two main reasons: a) attachments are not available from the web-based ticket system b) backup and troubleshooting.  The Camdram admins have the details for this account.  

The `virtual` file is always the canonical, up-to-date place to find out what routing is going on.

## **Quick ref**: changes to webteam@camdram.net

The only thing you need to change to amend webteam@camdram.net is the postfix `virtual` file above.  There are no mailing list managers or other software involved.  

* Add / remove lines for personal (forename.surname) email addresses as required (top of the file)
* Edit the final line starting `webteam@camdram.net` to reflect the intended set of recipients.

# After postfix: the support system

As stated above, email sent to websupport@camdram is passed into our web-based support ticket system.  This section describes how emails make it into this support system.  It assumes the reader is already familiar with the support system front-end and how tickets are dealt with.

## Delivery via procmail

Postfix passes support emails to the linux user account 'camdram' on antigone.  These emails are then picked up by another widely-used program running on antigone: [procmail][3].  The purpose of procmail is to actually _do_ something with each message, delivering it to a final destination.  Procmail is a digital postman.

[3]: http://en.wikipedia.org/wiki/Procmail

When postfix passes the support email to user 'camdram', procmail decides what to do with it based on another file of rules:

    ~camdram/camdram-procmailrc

The rules available to procmail are significantly more complex than those of postfix.  Postfix simply looked at the email address the message was going to, and passed it on accordingly.  Procmail can examine any of the headers attached to the email (`to:`, `from:`, `subject:`, and so on) and use conditional logic (AND, OR, NOT) to determine actions for different situations.

A useful and relatively very clear explanation of the syntax of `procmailrc` files exists [here][4].

[4]: http://partmaps.org/era/procmail/quickref.html

It is also worth noting that everything procmail handles for user `camdram` is logged at 

    ~camdram/procmail.log

### What does procmail do with support emails?

At the time of writing, this is what happens:

1. Any messages with header `X-Spam-Status` set to 'yes' get binned. 
2. Any other messages are passed to a PHP script for further processing.  
3. Relevant email headers (`X-Original-To`, `To`, `From`, `Cc`, `Subject`, `Content-Type`, `Content-Transfer-Encoding`) are passed to the PHP script as arguments.
4. The body of the message is passed to the PHP script via standard input.  
5. Note that attachments are not passed on by procmail.  Note also that the message "body" could include multiple versions of the same body text, for example a HTML and plain text version.

The `camdram-procmailrc` file is always the canonical, up-to-date place to find out what happens.

## Processing in PHP

All non-spam emails are passed by procmail to the following PHP script:

    ~camdram/mail-helper.php

This is outside of source control and of the web server's path: it's not directly accessible from the web.  The main purpose of `mail-helper.php` is to write the incoming message to Camdram's MySQL database, so it can later be accessed by the website front-end.  

However, `mail-helper.php` also does a few key pieces of pre-processing:
* If the email was originally sent to support-<number>@camdram.net then it is regarding an existing support ticket, rather than a new ticket.  PHP parses out the issue number so it can be written to the database separately to link to the original ticket.
* If the email is encoded in a way that isn't human-readable (either `base64` or `quoted-printable` encoding) then PHP converts it back to human-readable ASCII.  (This isn't working correctly at the time of writing: it doesn't cope with emails sent with both HTML and ASCII versions, among other things.)

Having done any necessary pre-processing, a Camdram library function `addSupport` is called, from the `support.php` file.  This performs a little extra processing (that may or may not have a good reason to be done separately) to ensure the text will display correctly in a browser:
* Convert special characters to their HTML entity equivalents.
* Add escaping slashes to quote marks and backslashes.
* Remove HTML tags from the body.

The `addSupport` function then writes the components of the email message to Camdram's database, and generates an email to the Camdram admin team to inform them that the new ticket exists.

# Remaining mysteries

* How do emails sent to support-<number>@camdram.net get routed correctly? They are not specifically handled by postfix, yet definitely end up being handled by procmail for user `camdram`.
* How is the `X-Spam-Status` header set? Which tool does Camdram use and how can it be controlled?