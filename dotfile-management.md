#programming #reference 
# How to store dotfiles
(https://www.atlassian.com/git/tutorials/dotfiles)
Recently I read about this amazing technique in an [Hacker News thread](https://news.ycombinator.com/item?id=11070797) on people's solutions to store their [dotfiles](https://en.wikipedia.org/wiki/Dot-file). User `StreakyCobra`[showed his elegant setup](https://news.ycombinator.com/item?id=11071754) and ... It made so much sense! I am in the process of switching my own system to the same technique. The only pre-requisite is to install [Git](git).

In his words the technique below requires:

No extra tooling, no symlinks, files are tracked on a version control system, you can use different branches for different computers, you can replicate you configuration easily on new installation.

The technique consists in storing a [Git bare repository](http://www.saintsjd.com/2011/01/what-is-a-bare-git-repository/) in a "__side__" folder (like `$HOME/.cfg` or `$HOME/.myconfig`) using a specially crafted alias so that commands are run against that repository and not the usual `.git` local folder, which would interfere with any other Git repositories around.
If you haven't been tracking your configurations in a Git repository before, you can start using this technique easily with these lines:

```git init --bare $HOME/.cfg  
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'  
config config --local status.showUntrackedFiles no  
echo "alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'" >> $HOME/.bashrc  
```

{ "type":"imkt.wpl.CodeBlock", "params": { } }

The first line creates a folder `~/.cfg` which is a [Git bare repository](http://www.saintsjd.com/2011/01/what-is-a-bare-git-repository/) that will track our files.
Then we create an alias `config` which we will use instead of the regular `git` when we want to interact with our configuration repository.

We set a flag - local to the repository - to hide files we are not explicitly tracking yet. This is so that when you type `config status` and other commands later, files you are not interested in tracking will not show up as `untracked`.

Also you can add the alias definition by hand to your `.bashrc` or use the the fourth line provided for convenience.
After you've executed the setup any file within the `$HOME` folder can be versioned with normal commands, replacing `git` with your newly created `config` alias, like:

```config status  
config add .vimrc  
config commit -m "Add vimrc"  
configadd .bashrc  
config commit -m "Add bashrc"  
config push
```
Install your dotfiles onto a new system (or migrate to this setup)
------------------------------------------------------------------

If you already store your configuration/dotfiles in a [Git repository](git), on a new system you can migrate to this setup with the following steps:
Prior to the installation make sure you have committed the alias to your `.bashrc` or `.zsh`:

```alias config='/usr/bin/git--git-dir=$HOME/.cfg/--work-tree=$HOME'```
And that your source repository ignores the folder where you'll clone it, so that you don't create weird recursion problems:

```echo ".cfg">> .gitignore```
Now clone your dotfiles into a [bare](http://www.saintsjd.com/2011/01/what-is-a-bare-git-repository/) repository in a "__dot__" folder of your `$HOME`:

```git clone--bare<git-repo-url> $HOME/.cfg```
Define the alias in the current shell scope:

```alias config='/usr/bin/git--git-dir=$HOME/.cfg/--work-tree=$HOME'```
Checkout the actual content from the bare repository to your `$HOME`:

```config checkout```
The step above might fail with a message like:

```error: The following untracked working tree files would be overwritten by checkout:  
    .bashrc  
    .gitignore  
Please move or remove them before you can switch branches.  
Aborting  
```

{ "type":"imkt.wpl.CodeBlock", "params": { } }

This is because your `$HOME` folder might already have some stock configuration files which would be overwritten by Git. The solution is simple: back up the files if you care about them, remove them if you don't care.
a possible rough shortcut to move all the offending files automatically to a backup folder:

```mkdir -p .config-backup && \  
config checkout 2>&1 | egrep "\s+\." | awk {'print $1'} | \  
xargs -I{} mv {} .config-backup/{}  
```

{ "type":"imkt.wpl.CodeBlock", "params": { } }

Re-run the check out if you had problems:

```config checkout```

{ "type":"imkt.wpl.CodeBlock", "params": { } }

Set the flag `showUntrackedFiles` to `no` on this specific (local) repository:

```config config --local status.showUntrackedFiles no  
```

{ "type":"imkt.wpl.CodeBlock", "params": { } }

You're done, from now on you can now type `config` commands to add and update your dotfiles:

```config status  
config add .vimrc  
config commit -m "Add vimrc"  
configadd .bashrc  
config commit -m "Add bashrc"  
config push
```

---
# How to make your Dotfile management a painless affair
(https://medium.com/free-code-camp/dive-into-dotfiles-part-2-6321b4a73608)

Dotfiles are a matter of personal preference, and so is their management. You should manage them your way. This article only provides general guidelines and common ways to deal with recurring tasks in dotfile management.

Setting Up Your Environment
===========================

Start with creating a directory for your dotfiles and `cd` into it. I like to have mine in the `Projects` folder in my home directory, but this is up to you
This is where we’ll have all our dotfiles. Let’s start by making this a git repository.

```$```
But there is a far better way to do this than using the `cp` command: the `rsync` command.

**Rsync**, which stands for “remote sync”, is a remote and local file synchronization tool. It uses an algorithm that minimizes the amount of data copied by only moving the portions of files that have changed. Thus, this approach is both more efficient and more scalable when it comes to syncing dotfiles. [This](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories-on-a-vps) article covers rsync in more detail.

Run this command to sync your dotfiles directory with your home directory:

```$ rsync . ~```

The command works in exactly the same way as the `cp` command. It copies the contents of the source (the current directory: `.`) to the destination (the home directory: `~`).
you may have utility scripts in your dotfiles directory which you may not want to copy to the home directory. In this case, you can exclude these files using the `--exclude` flag. In fact, you would rather not sync the `.git` directory within your dotfiles folder with your home directory. So here’s the updated command:

```$ rsync --exclude ".git/" . ~```
Symlinking
----------

Another approach to syncing dotfiles is creating symlinks from the dotfiles in your dotfiles directory to the home directory. If you don’t know what symlinks are, I suggest you read about it [here](https://www.cyberciti.biz/faq/creating-soft-link-or-symbolic-link/).
do so because of one major advantage over file copying based approaches - autoupdating.
Which means you don’t have to run your sync command/script every time you make a change.
You can symlink your `.bash_profile` to the home directory using the `ln` command with the `-s` flag (and the `-v` flag to make it verbose):

```$ ln -sv ~/Projects/dotfiles/.bash\_profile ~```
It is highly recommended that you have another script to bootstrap a new system with your dotfiles and setup your development environment.

One important thing you can use your bootstrap script for is installing packages and tools that you commonly use.
I don’t have to install all the things I use manually. Instead, I can clone my dotfiles from my remote repository and run the bootstrap script, which sets everything up for me. Since you may have a lot of things you use, it is best to separate this out into its own file. Check my `[brew.exclude.sh](https://github.com/ajmalsiddiqui/dotfiles/blob/master/brew.exclude.sh)` file out for an example.

Your bootstrap script should handle these things:

Making any relevant directories that you use (for example the `~/Projects` directory).

Call your sync script to sync your dotfiles with the home directory.

Install all the tools, utilities, languages, etc. that you commonly use.

[My bootstrap script](https://github.com/ajmalsiddiqui/dotfiles/blob/master/bootstrap.exclude.sh) is pretty minimal and handles all these things, so that might be a good place to start.

Splitting Up Your .bash\_profile
================================

As we add a lot of aliases and functions, we start to realize that the `.bash_profile` becomes rather big and cumbersome to manage. Let’s fix this problem.

The `source` command can be used within a script to execute the commands in the file given as an argument to the command. So we can create additional files to hold our functions and aliases and source them into our `.bash_profile`. It is a common convention to call these files `.functions` and `.aliases` respectively.

Create `.functions` and `.aliases` by using this command (while in your dotfiles directory):

```$ touch .functions .aliases```
cut and paste all the functions from your `.bash_profile` into `.functions` and all the aliases into `.aliases`. Finally, add the following lines to your `.bash_profile`:

```source .functions  
source .aliases
```

This is what’s happening when you open a new terminal window:

The `.bash_profile` is evaluated.

The `source .functions` command is executed and thus you can now use your functions.

The `source .aliases` command is executed and thus you can now use your aliases.

You can split the contents of your `.bash_profile` in any way you please and just `source` the relevant files. Note that you’ll need the `.functions` and `.aliases` files in your home directory, so make sure you sync your dotfiles folder with the home directory for your changes to take effect.
While this is sufficient to play with your dotfiles, there is one more important aspect of dotfiles that should be addressed: sharing.
[An introduction to Dotfiles: how to take control of your development environment](https://www.freecodecamp.org/news/dive-into-dotfiles-part-1-e4eb1003cff6/)
### Modifying the .bash\_profile

Usually, the first file that most people modify when they enter the world of dotfiles is the `.bash_profile` or the `.bashrc`. And for good reason. This file is loaded when you start your terminal, and its commands are executed at terminal startup.
#### Aliases

Aliases are simply short names/acronyms that you can assign to a longer sequence of commands in order to reduce how long you take to type it and thus increase your speed.
Type the following in your shell prompt:

```$ alias gpom='git push origin master'```

Now when you type `gpom`, `git push origin master` is executed! You’ve gone from 4 **words** to 4 **letters**! ?

But there’s a problem. Close your terminal, restart it, and try `gpom` again. Your alias is gone! This is because the alias is defined for the current terminal session.
Add the following line to your `.bash_profile` or `.bashrc` and save it:

```alias gpom='git push origin master'```

Now, whenever you start a bash terminal, the above alias is created. Life is already starting to get awesome!
Here are a few common aliases you might wanna use:

```alias home='cd ~'alias ..='cd ..'alias '?=man'#```
And you wanted to make an alias for this. But you can’t, since both `mkdir` and `cd` take arguments, and you can’t pass arguments to aliases.
If you’re a little rusty with functions in shell scripts, [here’s](https://medium.com/@madhavbahl10/your-perfect-kickstart-to-shell-scripting-857b81c0939b) a little reminder.
```Create a new directory and enter itfunction mkd() {     mkdir -p "$@" && cd "$_";}```

Again, you can put this in your `.bash_profile` and the function will be accessible during any terminal session.

> **Note:** You’ll have to restart your terminal for any changes to your `.bash_profile` to take effect. If this is a chore, run `source .bash_profile` to add your changes to the current terminal session. Even better, in the spirit of dotfiles, make an alias like `alias reload='source .bash_profile'`!
Here’s a list of a people whose dotfiles are much more expansive and might inspire you:

[pradyunsg](https://github.com/pradyunsg/dotfiles)

[mathiasbynens](https://github.com/mathiasbynens/dotfiles)

[paulmillr](https://github.com/paulmillr/dotfiles)

[holman](https://github.com/holman/dotfiles)

---

- See also [Can someone explain hosting .dotfiles on github?](https://www.reddit.com/r/archlinux/comments/a3zli3/can_someone_explain_hosting_dotfiles_on_github/ebadj0v/)
