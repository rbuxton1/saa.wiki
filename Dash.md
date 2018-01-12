# Quick overview
 The `/dash/` directory in SAA is mostly stuff thats to do with logging in. All the file names are pretty much explanatory of what they do, the most complex of all these is definitely `dashboard.php`, since it includes the code responsible for allowing people to upload files to the database. It also determines if you are an admin, which should be fairly obvious of why its important. Below is a list of all the files included within the directory and their importance.

## `approve.php`
 This file is the page that admins are sent to to allow/deny art from hitting the live database. This page includes the session, so to be able to get to it you have to be logged in and the database needs to have a `1` in the `admin` column for that user. The rating is a numeric value, positive will result in it going to the live database with that rating and negative removes it from the database along with deleting the file from the disk.
## `config.php`
 STUB
## `dashboard.php`
 STUB
## `login.php`
 STUB
## `logout.php`
 STUB
## `register.php`
 STUB
## `session.php`
 STUB

