# Basic requirements
 SAA has been designed to run on a Ubuntu based Linux distro though others can be used but specific commands and info will not be specified here. This tutorial is based off the idea that you already have a Ubuntu server up and running with sudo permissions and you're connected to the shell somehow. 
## Step 1 configuring the server
 SAA requires MySQL, PHP, and Apache2. Since Im lazy, I found that running `sudo apt-get install phpmyadmin` will catch and install all the required programs, but will require you to go a little mid-evil on MySQL, as you'll quickly realize that there's no password for the root account on the MySQL server (or at least none that I could find).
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
  So we want ideally want two users (you can only use `saaUser` if you'd want) for the SAA setup, and three tables on our database.  
  Tables are fun right? Well regardless of the amusement one is able to gleam from them, we have to make three to get this thing up and running. We need `user`, `pendingArt`, and `liveArt`. So we get back into the MySQL prompt with `mysql -u root -p` and then by typing in whatever our password was from before. Now that were in were going to create a new database called `saa` for all of these new tables to go into.  
  In terms of users we first want `saaUser` which is the user that the PHP uses which only has `INSERT`, `REMOVE`, and `SELECT` permissions on `pendingArt`, `liveArt`, and `user`.  
  Now we want `saaAdmin`.
## Configuring Apache and pulling the code
Stub
