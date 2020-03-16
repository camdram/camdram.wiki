Generate a bunch of passwords on your local machine:
```bash
head -c 100 /dev/urandom | base64 | cut -c 1-12,13-24,25-36,37-48 --output-delimiter=' '
```

On Antigone, assuming a new user's CRSID is spqr1:
```bash
sudo adduser spqr1
groups spqr1
# Output:
# spqr1 : spqr1
sudo usermod -aG sudo,camdram,db-backup spqr1
groups spqr1
# Output:
# spqr1 : spqr1 sudo camdram db-backup
sudo mysql -u root
```

At the MySQL prompt:
```mysql
CREATE USER 'spqr1'@'localhost' IDENTIFIED BY 'password2';
GRANT ALL ON *.* TO 'spqr1'@'localhost';
```
At https://www.camdram.net/societies/camdram/admin/edit, add the new admin's email in the box.

Back at the console:
```bash
camdram-console camdram:admins --grant=spqr1@cam.ac.uk
sudo -u postal /home/postal/app/bin/postal make-user # use your third password
```

