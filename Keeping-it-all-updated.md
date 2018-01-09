## Whats new with SAA!
 Im not sure! Luckily I dont have to keep track of it, thats what GitHub is for! Although we have an `update.sh` included it doesnt really work so youre going to have to run the following commands yourself:
1. `git pull` pulls the latest updates. Im not super good with git myself yet so you there might be a little bit more to it than that but as of writing this it works for me. I will try to remember to change this if I find a better way, or I will include it in the shell file.
2. `chmod 777 APACHE_LOCATION/uploads` to make sure images can be uploaded.
## Development branch!
 Thats right, no more writing changes directly to the master for us! New code and changes now goes out into the development branch where we end up testing it a little before we slap it onto the production stuff. This branch is called `dev`, and you should feel free to pull from it. The main plans for this branch is for us to test out cool new features and be able to cherry pick just the ones that we want and put them into production. This will help keep us from breaking the main installation and from having to do roll-backs. Wee!
