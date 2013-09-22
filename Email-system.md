This is intended as an overview of how everything email-related works on Camdram.  It is aimed at the technically-minded reader, familiar with Camdram and with linux, but who doesn't know any specifics about how electronic mail works.  

_NOTE: Camdram's current host server is called 'antigone'._

# Initial email routing

Email for the @camdram.net domain is all handled on antigone itself: that is, DNS passes email for the domain to antigone.  Antigone runs a common piece of software called [postfix][1] to handle email initially.  

Camdram uses postfix's "[virtual alias table][2]" feature to determine what happens to emails.  The key to this is a textfile: `/etc/postfix/virtual`.  The `virtual` textfile is essentially a list of rules: "When the email's `to:` address is X, do Y with it."

For example, one line in `virtual` might be: 

    bob@camdram.net bob@gmail.com

This would redirect any email sent to bob@camdram.net, passing it on to bob@gmail.com.

Making changes to email routing is essentially a case of editing `virtual` with your favourite text editor, then running the following command (as root) to pick up the changes:

    postmap /etc/postfix/virtual

## What email routing happens for Camdram?

1. For each Camdram admin, email sent to forename.surname@camdram.net is passed to their personal email accounts.
2. Email sent to webteam@camdram.net is passed to all the forename.surname@camdram.net addresses.
3. Email sent to "retired" Camdram admins, or to alumni@ or webmaster@, is passed to webteam@camdram.net.
4. Email sent to admin@camdram.net is passed solely to Alex B, who manages Camdram's hosting, DNS records etc.
5. Email sent to either websupport@camdram.net or support@camdram.net is passed to the local user account 'camdram' on antigone (see below for what happens next).  It is also passed to a Gmail account.  The Camdram admins have the details for this account: it is needed rarely but used for archive and for accessing attachments sent to the support email addresses.  (Attachments are lost from support emails at a later stage.)

## Summary for managing changes to webteam@camdram.net

The only thing you need to change to amend webteam@camdram.net is the postfix `virtual` file above.  There are no mailing list managers or other software involved.  

* Add / remove lines for personal (forename.surname) email addresses as required (top of the file)
* Edit the final line starting `webteam@camdram.net` to reflect the intended set of recipients.

# After postfix: the support email system

**To be written.**

[1]: http://en.wikipedia.org/wiki/Postfix_(software)
[2]: http://www.postfix.org/virtual.5.html