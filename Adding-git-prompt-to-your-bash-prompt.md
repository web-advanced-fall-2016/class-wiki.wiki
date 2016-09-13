When you open your terminal application ( or even when you open a new shell tab/window ) you will get endless command prompts where you can input your desired command and see the results right away. As you have already noticed, every command line is usually prefixed with several strings providing you with information such as `HOSTNAME` or `TIME` or ... . This prefixed chunk of string is called **Bash Prompt** This is how my bash prompt looks like:    

<img src="https://github.com/web-advanced-fall-2016/class-wiki/blob/master/assets/img/sample-prompt.png" width="350px">    

The texts in Green,Blue and Yellow are the prefixed bash prompt that I will get for all the new line of commands. Basically, everything before `$` sign is my prompt and provide me with additional information. Your prompt might (most probably) different from me. Anyone can customize the prompt in order to meet his/her needs. What determines or designates the structure and the style of your bash prompt are `PS{n}` variables that get loaded every time you open a new Shell.  Also, you can change this variable for your current open shell, go ahead and put in these commands in your shell:    

1. `echo $PS1`    
  This is what I get:    
<img src="https://github.com/web-advanced-fall-2016/class-wiki/blob/master/assets/img/echo-ps1.png" width="350px">    
2. `PS1="this command will change your bash prompt to this string$ "`    
  This is what I get:    
<img src="https://github.com/web-advanced-fall-2016/class-wiki/blob/master/assets/img/ps1-temp-change.png" width="350px">    

Well, this new bash prompt is just temporary and will go away when you open a new shell. In order to make this bash prompt permanent, you should assign `PS{n}` variables in a `~/.bashrc` file. Every time you open a new shell, it'll load and execute this file which makes it permanent. For more information on the available variable that you can use in your bash prompt or how to make them colorful look into the following links:    

[Bash Prompt Basics](https://linuxconfig.org/bash-prompt-basics)    
[Another good walkthrough](http://www.cyberciti.biz/tips/howto-linux-unix-bash-shell-setup-prompt.html)    
[Online Bash Prompt Generator](http://bashrcgenerator.com/)    

Now that we know what bash prompt is, we want to leverage from git-prompt.sh in our bash prompt. This script will gives us helpful information about the current state of our git repositories( if any in the current directory ). Like which branch are we looking at, or if there are any staged files or any modified files. This is how your bash prompt will look if you have git-prompt.sh integrated:    
    
<img src="https://github.com/web-advanced-fall-2016/class-wiki/blob/master/assets/img/git-prompt.png" width="350px">    

Right at the end of the prompt you can see that we are in `master` branch and `%` sign show that we have Untracked files. Also `<>` shows that this branch has an upstream branch in a remote repository.    

##Setup your bash environment
Basically, you have to download `git-prompt.sh` from `https://github.com/git/git/blob/master/contrib/completion/git-prompt.sh` and place it somewhere in your computer (Home Folder?) and then link this file to your `~/.bashrc` to use it. For details on how to do so on yourself, read the readme section at the beginning of `https://github.com/git/git/blob/master/contrib/completion/git-prompt.sh`.    
  
That said, I have uploaded a compressed folder which had been put together by [@Roy Vanegas](http://roy.vanegas.org/). It's [**here**](https://github.com/web-advanced-fall-2016/class-wiki/blob/master/bash_environment.zip?raw=true) on our [class-wiki](https://github.com/web-advanced-fall-2016/class-wiki/) repository. Go on and download the folder. Uncompress it and move the content to your Home directory(`cd ~`). Replace it them if you already have them. If you don't want to lose your current `~/.bashrc` or current `~/.bash_profile` config, make a copy of it before replacing it with the new ones. For instance like this: `cp ~/.bashrc ~./bashrc.backup`.

If you can't view the hidden files in your Finder, open your terminal and put in these two commands:     
* `defaults write com.apple.finder AppleShowAllFiles YES`    
* `killall Finder /System/Library/CoreServices/Finder.app`






