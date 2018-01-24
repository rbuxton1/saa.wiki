# Quick overview
 The `/dash/` directory in SAA is mostly stuff thats to do with logging in. All the file names are pretty much explanatory of what they do, the most complex of all these is definitely `dashboard.php`, since it includes the code responsible for allowing people to upload files to the database. It also determines if you are an admin, which should be fairly obvious of why its important. Below is a list of all the files included within the directory and their importance.

## approve.php
 This file is the page that admins are sent to to allow/deny art from hitting the live database. This page includes the session, so to be able to get to it you have to be logged in and the database needs to have a `1` in the `admin` column for that user.

![user table](https://lh6.googleusercontent.com/scq28ofvjXp6NGSrwhXdqUUnP9tXVKeTHAY6yAP5QEze_ZedzY91VOoRFw8Z98AlUlrAdyp-It7ivhcuCGqD=w1441-h678)

 The rating is a numeric value, positive will result in it going to the live database with that rating and negative removes it from the database along with deleting the file from the disk.
## config.php
 This file mostly just deals with the database and creating a connection that all the subsequent files can call on. It also includes a `$version` variable, thats just so that on the front page and in footers we can make it look cool. By far `$db` is the most important part of this file.
## dashboard.php
![dashboard](https://lh3.googleusercontent.com/nO5y_qmK3XAUeJ5WuYSMga_rgE7sTFkk6NFbr1C5X_cLaFDxwjA4E6-Rwygp-K2Sc9PXjM4h6fvGvM1ERrUR=w1441-h678-rw)

 This file does a lot of work and probably deserves its own page. 
 When the page is first loads the code at the top. This just gets us basic stuff about the user and will redirect them if they haven't logged in yet. It also pulls the database to check if this user is an admin, which is key for showing them the link to the admin page.
 In the next bit its handling the uploads. First it pulls the username, title, and extra data that they had for it, and clean that data. Then the uploaded image is given a file name which is a random string consisting of all possible characters. We then check to make sure it actually is an image, that the name hasn't been taken, and that it can be successfully uploaded. Once uploaded the code gives a little celebratory message and thats it for that section.
## login.php
![login](https://lh3.googleusercontent.com/a6uJV1-c8wHmeBtpWxct4OTmGVAVBkeWK_hj7AlSrGOOOYAAocwent42GJ_ioTgZsa4dNzAoYDOwBUCWi-w7=w1441-h678)

 `login.php` just takes the username and email passed to it and hashes the password and checks it to the database. If it looks good, it will create a session and push the user to the dashboard page. Not much more here!
## logout.php
 All this file does it break the session thats created by `login.php` and used by `dashboard.php`. Quick and easy!
## register.php
![register](https://lh4.googleusercontent.com/XFNRLUzgXuUd34HbRyfKDoLmKmkYOrNQ3QP8OvN4RqdY0yYSayFF6_SNkiWjP2TxeFvHQVhAPAZ9q1zu0pg7=w1441-h678)

 Pass it a username (usually a email but it doesn't have to be) and a password typed out twice, and it'll make you an entry in the user table! All the passwords are hashed before they're sent to the table too.
## session.php
 I kept mentioning that login session and here it is! This makes sure that you have to logged in to be able to do anything on the dashboard pages and it makes sure that if you're not you will get redirected to the login page.

