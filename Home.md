Welcome to the UVic2.9 wiki!
This version of the UVic climate model is used and developed by various groups around the world.
Basic info for UVic is available at http://climate.uvic.ca/model/
Info for MOBI is available at http://people.oregonstate.edu/~schmita2/Models/MOBI/index.html

Follow these steps to use git to download, use, modify and contribute:
1. Create a fork on github 
* in a browser goto the main repository https://github.com/OSU-CEOAS-Schmittner/UVic2.9 
* click on the fork button in the upper right. Your fork URL will be something like https://github.com/your_github_username/UVic2.9 (my fork url is https://github.com/andreasschmittner/UVic2.9).

2. Clone your fork onto your local machine. On the command line type:
* `git clone https://github.com/your_github_username/UVic2.9`
* `cd UVic2.9`
> The following command shows the remote repository, which by default was given the name "origin"
* `git remote -v`

3. Add the main repository for exchange with your local server:
* `git remote add upstream https://github.com/OSU-CEOAS-Schmittner/UVic2.9`
> In git the main repository will now be known as “upstream”, in contrast to your fork on the server (“origin”). 
* `git remote -v`
> Now shows you both remote repositories. If the main repository had been changed after you’ve forked from it, you could pull in those changes:
* 'git pull upstream master'

4. Create a new branch
* `git checkout -b new-UVic-feature`
> This command does two things. It creates the branch "new-UVic-feature" and it switches to it. You can achieve the same with two separate commands: `git branch new-UVic-feature` and `git checkout new-UVic-feature`

3. modify the code
* edit the code in updates/latest

3. add the new directory
> git add 07

4. commit your changes
> git commit

5) push your changes to github
> git push origin master

You're all done! Congratulations! And thank you for contributing!


***
