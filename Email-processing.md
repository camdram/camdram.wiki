Below is a summary of how incoming and outgoing e-mails are processed on Antigone

## Postal
The Postal MTA (https://postal.atech.media/) is set up at http://mail.camdram.net/. It is bound to the SMTP ports on Antigone to handle all incoming and outgoing mail. The Postal Wiki (https://github.com/atech/postal) is a useful resource.

Outgoing e-mail (from services running on Antigone) is forwarded to a Loho MTA for onward delivery to its destination. Incoming e-mail (received from Loho) is processed according to the rules configured in the Postal GUI - potential endpoints are an HTTP request, another SMTP server or direct forwarding to one or more outgoing e-mail addresses.

All outgoing SMTP requests require authentication and for logging/auditing purposes separate accounts are set up for each service (support, production, dev and Postal itself). Credentials are set up in the Postal GUI.

Postal has to bind to port 25, which is ordinarily a privileged port which is only available to `root`. The following must be run to allow Ruby to do this as the `postal` user - this might need to be redone if the Ruby executable is upgraded.

```
sudo setcap 'cap_net_bind_service=+ep' /usr/bin/ruby2.3
```

## SpamAssassin
Postal is configured to filter all incoming e-mail using SpamAssassin before processing. Some custom rules are maintained in /etc/spamassassin/local.cnf

Spam that exceeds the initial threshold can be viewed in a holding area in the Postal interface; spam that exceeds a higher threshold is rejected outright. The thresholds are set in Postal.

## Transactional e-mail from Camdram
The Camdram codebase uses the Swiftmailer PHP library (https://swiftmailer.symfony.com/) to send e-mails. It is configured (in the parameters.yml for each instance) to connect to Postal using SMTP for all outgoing transactional e-mails (show notifications, new account notifications etc).

## Support e-mail
A fork of Brimir (https://github.com/camdram/brimir) is hosted at http://support.camdram.net to handle support requests.

Incoming e-mail to support@ is forwarded to a POST endpoint in Brimir using a Postal rule. Brimir is configured to use a 
Postal SMTP credential for outgoing e-mails.

## Linux mailboxes
SSMTP (https://wiki.debian.org/sSMTP) is set up to forward all Linux mailboxes to the local SMTP server so that all mail is processed in one place. This accounts for system messages (such as cron failures). It is configured in /etc/ssmtp/ssmtp.conf

SSMTP is apparently no longer maintained so we should maybe replace it with something else.