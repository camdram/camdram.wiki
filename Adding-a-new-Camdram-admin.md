These instructions detail how to add a new Camdram Web Team member to all our systems. It is assumed that this new member's CRSid is `spqr2`.

## Create them a Linux account on Antigone

```bash
sudo adduser spqr2
sudo usermod -aG adm,sudo,www-data,db-backup,camdram,deploy spqr2
```

## Create them a MySQL account

```bash
# First generate a random password.
dd if=/dev/urandom bs=1 count=128 2>/dev/null | sha256sum | base64 -w 0 | cut -c 1-32

# Then load up a MySQL console.
sudo mysql -u root
```

```mysql
CREATE USER 'spqr2'@'localhost' IDENTIFIED BY 'random_password_from_above';
GRANT ALL ON *.* TO 'spqr2'@'localhost';
```

## Create them a Postal account

```bash
sudo postal make-user
```

Go to https://mail.camdram.net/users. First add them as an ordinary user with access to the 'Camdram' organisation, then make them an admin. You have to do it this way or else Bad Things will happen. You can check that a user account retains its mapping to the Camdram organisation after having been made an admin by selecting 'No - do not grant admin access' and ensuring that the Camdram checkbox is ticked, before pressing the 'Back to user list' button to cancel.

## Make them an admin in prod

```bash
/usr/local/bin/camdram-console camdram:admins --grant=spqr2@cam.ac.uk
```

## Add them as a Camdram society admin

Go to https://www.camdram.net/societies/camdram/admin/edit and add their account email address.

## Add them as an SRCF society/group admin

Go to https://control.srcf.net/societies/camdram/admins/add and type in their CRSid.

## Make them a member of the GitHub organisation

Go to https://github.com/orgs/camdram/people, click 'Invite member' and type in their email address.

## Add their email to email-webtools

Login to the SRCF, then:

```
nano /societies/camdram/ewt/.env
sudo -Hu camdram XDG_RUNTIME_DIR=/run/user/$(id -u camdram) systemctl --user restart email-webtools
```