202005121000
#reference #TIL [[linux]] 

### e.g. Working on [[Obsidian]] AppImage file
#### Prerequisites:
- Download latest Obsidian AppImage
- `Obsidian*.AppImage` file made executable (ask if you need help doing this).
- Download a `.png` Obsidian icon. I couldn't find one very quickly online so I used the one found on discord sidebar (found by digging in the developer tools on this webpage) - https://cdn.discordapp.com/icons/686053708261228577/1361e62fed2fee55c7885103c864e2a8.png?size=256
- Download the `.deb` file of `appimaged` found on the releases tab of this repository https://github.com/AppImage/appimaged/.


#### Steps:
1. If you have not yet installed `appimaged`, I recommend doing so, it is a daemon that monitors your system and will create desktop symlinks for AppImages that do not have them. You can do this by downloading the `.deb` file compatible with your system (for me this was the `amd64.deb` file) and double clicking it. 
2. Create a folder in your Linux files called obsidian.
3. Move the executable Obsidian AppImage, and the png that you downloaded into this folder.
4. Use the Terminal for the following steps.  
5. Move the folder to `/usr/local/bin/` with this command. *(For someone more knowledgable with Linux, please correct me if there is a better place to move these files to!)*
```mv obsidian/ /usr/local/bin/``` 
6. Then run the command 
```appimaged```
7. Once it has finished running, you can exit the process with `Ctrl+C`. If you check your App Finder, you should already have an icon showing, but the app name is likely `Obsidian (0.6.0)` or whatever version you've downloaded. So to fix this, keep going..
8. Next, from the Home directory, *(which you should still be on, but in case you're not, you can get back to it with the following terminal command `cd ~`)* You will be accessing a hidden folder, you can find all of these folders with the command `ls -a` 
9. Open the directory where appimaged has created a new .desktop file 
```cd .local/share/applications/```
10. Edit the file which will have a title like `appimagekit_*-Obsidian.desktop`, using your favorite text editor (vim, atom, vscode, etc)
11. Remove the version number from the `Name=Obsidian (0.6.0)` key to be just `Name=Obsidian`
12. Save the file and you're done!