The purpose of this page is to define what the email builder should be able to do and how it works. 

# Overview

The email builder allows a user to automatically generate an email based on current show adverts. The email output will be HTML, and on command this will be sent to an address specified.

# Selecting Adverts

At present, adverts are stored in the database in a variety of classes; the email builder should be able to draw from all these sources.

A (possibly non-exhaustive) list of sources includes
* Audition
* Application
* TechieAdvert

(All of the above are classes in CamdramBundle/Entities)

The email might only want to offer adverts for a subset of roles - for example designer roles. In the longer term it would be good to show/hide these automatically, but that may be too big a step for now

Adverts should be shown where they have not expired. The user editing the email can manually specify that certain adverts and/or shows should not be shown.

## Remembering choices between sessions

* Although adverts will change frequently, it is likely that some adverts will still exist the next time the email is sent. Ideally the email template would remember these choices from a previous email.
* Occasionally an addendum is sent, which may only include the details of 1 or 2 shows. In this case we would want to send the full email next time it's used.

# Email Content

The email will consist of the following format: 

* Headers, including user-specified CSS styling
* Initial Boilerplate - this could include opening divs that contain the entire email, and/or images to head the email. This should be stuff expected to change rarely.
* Introductory text. This is text/html that is expected to change on a frequent basis.
* One or more of the following, auto-generated:
** List of shows in that advert, in date order, with links to the show details later in this email
** List of roles in that advert, in role order, with links to the show details later in this email.
** Show details - all shows, listed in date order, with a list of all roles they are looking for & background paragraphs on the show. Links should be provided to appropriate camdram pages.
* Final Boilerplate - allowing closure of anything from the initial boiler plate

Before attempting to send, we should (a) parse the message to ensure it's valid HTML, and (b) show a preview to the user.

# Security

Only certain users should have access to the email builder. An admin can view and edit all email templates. A non-admin user can only edit or view the templates they have been assigned to, but can assign this right to other users (to simplify handover)

# User Actions

## Editing Introduction

The user can edit the introductory text. It is based on the last full email that was sent.
The user should be able to either edit it as plain text, or as HTML. (Possibly allow some form of wikitext?) 

## Editing Boilerplate & CSS

This should be in a sub page to discourage it being edited for each email.

## Altering displayed adverts

This could include

* Hiding a role from an advert
* Hiding all occurrences of a role from the email
* Hiding a show from an email.

If all adverts referring to a show are hidden, that show is itself hidden.

## Viewing a preview

Open an iframe or a separate browser window showing how the email should look.

Any HTML errors should be highlighted as best as possible and presented to the user.

## Sending the email

The intention is that these emails be sent to a small number of addresses, one of which would be a list address. The email builder itself should not be used as a list server.

One nice feature in V1 was BCCing the advert to the contact addresses for each advert, so they would know that the advert has been sent.

