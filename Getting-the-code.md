# Getting the code
Before starting, make sure you have "Git" installed and have access to the [discobots2587 Github page](https://github.com/discobots2587). Go to the [Home](Home) wikipage for details on doing this setup.

The convention for showing command line interface (CLI) usage is to prepend the CLI command with `$ ` to signify that you are running it in a linux shell such as BASH. We will use "Git Bash" as our linux shell for Windows machines. MacOs already has "Terminal" which you can use. For example:

`$ ls` - Run the "ls" command in the terminal, which lists all of the contents of the current directory 

## Create a project folder (if necessary)
You'll need an easily accessible area where you can organize all of your current and future discobots code. Based on your preference, make a "discobots2587" folder on your "Desktop" or in your "Documents" folder. Instructions below will assume you use the "Git Bash" terminal for Windows or "Terminal" for MacOS.
1. Change directory (cd) to your "Desktop" or "Documents" folder.

   `$ cd ~/Desktop` or `$ cd ~/Documents`

   NOTE: The path may look a bit different on Windows where you might need to through a "users" directory and your user profile's directory.
2. Make a new directory (mkdir) called "discobots2587".

   `$ mkdir discobots2587`
3. Change directory (cd) to your "discobots2587" folder.

   `$ cd discobots2587`
4. Confirm you are in your "discobots2587" folder and are ready to move on

   `$ pwd` - should show the full path and should end with "discobots2587"
   ```
   pvu@peters-mbp:~/Desktop/discobots2587$ pwd
   /Users/pvu/Desktop/discobots2587
   ```

## Clone the "2020-InfiniteRecharge" Git repository
The code is hosted on GitHub at this link: https://github.com/discobots2587/2020-InfiniteRecharge.
1. Open the Github link in your browser.
2. Click the green "Clone or download" button and copy the link (should be https://github.com/discobots2587/2020-InfiniteRecharge.git)
3. In your existing "Git Bash" terminal, clone the repo in your "discobots2587" directory.

   `$ git clone https://github.com/discobots2587/2020-InfiniteRecharge.git`

   ```
   pvu@peters-mbp:~/Desktop/discobots2587$ git clone https://github.com/discobots2587/2020-InfiniteRecharge.git
   Cloning into '2020-InfiniteRecharge'...
   remote: Enumerating objects: 167, done.
   remote: Counting objects: 100% (167/167), done.
   remote: Compressing objects: 100% (69/69), done.
   remote: Total 167 (delta 52), reused 165 (delta 50), pack-reused 0
   Receiving objects: 100% (167/167), 81.56 KiB | 1.73 MiB/s, done.
   Resolving deltas: 100% (52/52), done.
   ```
4. Confirm the code was cloned properly
   ```
   pvu@peters-mbp:~/Desktop/discobots2587$ ls
   2018-PowerUp  2020-InfiniteRecharge  2020FRCGameSeasonManual.pdf
   pvu@peters-mbp:~/Desktop/discobots2587$ cd 2020-InfiniteRecharge/
   pvu@peters-mbp:~/Desktop/discobots2587/2020-InfiniteRecharge(master)$ git status
   On branch master
   Your branch is up to date with 'origin/master'.

   nothing to commit, working tree clean
   ```
## Extra setup to increase coding productivity
1. Create a `.bash_profile` file in your home directory (`~`) with the following contents
   ```
   if [ -n "$BASH_VERSION" ]; then
      # include .bashrc if it exists
      if [ -f "$HOME/.bashrc" ]; then
         . "$HOME/.bashrc"
      fi

      if [ -f "$HOME/.git-completion.bash" ]; then
         . "$HOME/.git-completion.bash"
      fi

      # Setup environment variables
      export DISCOBOTS2587=~/Desktop/discobots2587
      export DEEPSPACE=$DISCOBOTS2587/2020-InfiniteRecharge/
      export DEEPSPACE_CODE=$DEEPSPACE/src/main/java/frc/robot

      # Always start in your current project
      export CURR_PROJECT=$DEEPSPACE_CODE
      cd $CURR_PROJECT
   fi
   ```

   NOTE: Going forward, you can use $<environment_variable_name> with any linux command for convenience.
   ```
   pvu@peters-mbp:~$ ls $DEEPSPACE_CODE
   Main.java  OI.java  Robot.java  RobotMap.java  commands  lib  subsystems  util
   pvu@peters-mbp:~$ cd $DEEPSPACE_CODE
   pvu@peters-mbp:~/Desktop/discobots2587/2020-InfiniteRecharge/src/main/java/frc/robot(master)$ ls
   Main.java  OI.java  Robot.java  RobotMap.java  commands  lib  subsystems  util
   ```
2. Setup your contact info which is used in your Git commits

   ```
   $ cd $DEEPSPACE
   $ git config user.name "YOUR_GITHUB_USERNAME" # This should be your GitHub username
   $ git config user.email "YOUR_GITHUB_EMAIL"   # This should be your email associated to your GitHub account
   ```