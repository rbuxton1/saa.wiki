# Basic requirements
 SAA has been designed to run on a Ubuntu based Linux distro though others can be used but specific commands and info will not be specified here. This tutorial is based off the idea that you already have a Ubuntu server up and running with sudo permissions and you're connected to the shell somehow. 
## Step 1 configuring the server
 SAA requires MySQL, PHP, and Apache2. Since Im lazy, I found that running `sudo apt-get install phpmyadmin` will catch and install all the required programs, but will require you to go a little mid-evil on MySQL, as you'll quickly realize that there's no password for the root account on the MySQL server (or at least none that I could find). **My second attempt with setting this up on a test box didn't go so well. PHPMyAdmin wasn't playing nice with MySQL so I ended up installing MySQL separately, that seemed to work**
 My technique comes from [this post about how to reset the root password on MySQL](https://askubuntu.com/questions/766900/mysql-doesnt-ask-for-root-password-when-installing/766908#766908). Essentially youre going to want to run the following commands to get this to work:
1. `$ sudo service mysql stop` This will stop the SQL service so that we can restart it in a horribly insecure state.
2. `$ sudo mkdir /var/run/mysqld; sudo chown mysql /var/run/mysqld` This will create some directories necessary for the evil we are about to do to the server.
3. `$ sudo mysqld_safe --skip-grant-tables&` This starts the SQL service without loading the tables regarding permissions. Note that here the terminal kind of froze for me, so I had to hit enter. It popped me right back out to the command line. I don't know what that was about and I don't really mind because everything seems to be working fine.
4. `$ sudo mysql --user=root mysql` Now we log in as root. You'll notice that the prompt will change to `mysql>`
5. `mysql> update user set authentication_string=PASSWORD('new-password') where user='root';` and then `
flush privileges;` This will reset the password for root with what ever is inside that `PASSWORD('')` bit. Note that we are using 5.7 on our set up, for older versions check the link.
6. `mysql> exit` To get us out of the MySQL service
7. `$ sudo service mysql restart`
  
And now we enjoy! I log in through PHPMyAdmin because I'm a sucker for the GUI but that's up to personal preference. Next we have to configure users and all that jazz. We should probably use this root account to create an administrator and application account which we then delegate some permissions to and then lock it, but for the sake of time and such I neglect that. I recommend it though.

## Configuring the database (users and tables)
  Making the database. Step Numereo Uno. Okay. All you gotta run is `mysql> CREATE DATABASE saa;`. So begins the database fun.<br><br>
  So we need one user for the SAA setup, and three tables on our database. I'm going to use the command line to set these up just because here its easier to limit the privileges that these users have. Once into the MySQL prompt (type `mysql -u root -p`, and then enter in the password you created earlier), I'm going to run `mysql> GRANT SELECT ON saa.* TO 'saaUser'@'localhost' IDENTIFIED BY 'D0gs_l1k3_art!';` to create the user that the program runs under, and the select permission. Then we will need to run `GRANT INSERT ON saa.* to 'saaUser'@'localhost';`, and `GRANT DELETE ON saa.* to 'saaUser'@'localhost';` so that it can do everything that it needs to do. I tried to run this as one big command but it wouldn't go so no biggie well just do it this way.<br><br>
  Tables are fun right? Well regardless of the amusement one is able to gleam from them, we have to make three to get this thing up and running. We need `user`, `pendingArt`, and `liveArt`. Since I'm lazy as we've already discussed, I'm going to use the prompt again. Running `USE saa;` then `CREATE TABLE user (id INT NOT NULL PRIMARY KEY AUTO_INCREMENT, email VARCHAR(50), admin INT, password VARCHAR(100));` will create our table for users, `CREATE TABLE pendingArt (id INT NOT NULL PRIMARY KEY AUTO_INCREMENT, title VARCHAR(30), src VARCHAR(30), tags VARCHAR(100), rate INT, artist VARCHAR(50), data VARCHAR(500));` will make the pending art table, and `CREATE TABLE liveArt (id INT NOT NULL PRIMARY KEY AUTO_INCREMENT, title VARCHAR(30), src VARCHAR(30), tags VARCHAR(100), rate INT, artist VARCHAR(50), data VARCHAR(500));` will make the live table that can be viewed.<br><br>
 That should be that! On to Apache!
 They should look like these:
![liveArt](https://lh3.googleusercontent.com/tO8ienKDx3ABDmhN7OR2YWgefsoI-gacyIC6uUjlgOfDtdb1Lnvlwken_QkuOJ4OF1a4kjEUx6BSzBjtv-Us=w1441-h678-rw)

![user table](https://lh6.googleusercontent.com/qBmCaxmsR54MoLKF3sulRRl2blHYTYrxNkDXmU976VbMopn_eoVVIGzPgh1OVGlw1m7ETaet8XRF3up5ronW=w1441-h678-rw)

![pending art](https://lh6.googleusercontent.com/YXvaAgLDs8Yq6RwzeQbDn4Z_Va2jproYy-1zdCOamtHaCN4X2lYBBO89g70ZJlGLYCBDkZdZTCny57GA6dex=w1441-h678-rw)
## Configuring Apache and pulling the code
 Thanks to [fellow GitHub user hsb4995](https://github.com/hsb4995/Apachange) theres a neat little script to change the Apache running directory. I like to change it to whatever user is running its home directory because its easier for me to SSHFS in if something really blows up, also less permission game when it comes to funny server stuff. Totally personal preference though. From the shell run `git clone https://github.com/rbuxton1/saa YOUR_DIR` and then `mkdir YOUR_DIR/uploads`, and finally `chmod 777 uploads`. SAA should now be set up and working!
