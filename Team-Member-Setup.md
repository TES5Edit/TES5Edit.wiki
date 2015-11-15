### Getting Set Up

To get started, you'll need:

* A GitHub account
* A Git client, e.g. [GitHub for Windows](http://windows.github.com/)
* A text editor, e.g. [Notepad++](http://notepad-plus-plus.org/)
* [TortoiseGit](https://code.google.com/p/tortoisegit/) - Used for things GFW does not provide such as resolving conflicts
* [MySysGit](https://msysgit.github.io/) - Used for things GFW does not provide such as resolving conflicts

Instructions will show how to make a commit using GitHub for Windows (GFW).

### Cloning the Repository

Click the +v in the Upper left corner

![Select Repo](http://i.imgur.com/KjNqhPP.jpg)

Click Clone and ignore the Name and Local Path

![Clone](http://i.imgur.com/2Z327w8.jpg)

Select the orginization, then the Repo which will be TES5Edit, then click Clone.

![Choose Clone](http://i.imgur.com/jjBJZzE.jpg)

Browse to where you want the files stored

![Browse](http://i.imgur.com/74A5EQ5.jpg)

You will see a progress bar.

![Progress Bar](http://i.imgur.com/UOHyhSW.jpg)

Once the Clone is finished select the Repo on the Left side.  Git for Windows will default to the Changes Tab and the master branch.  Select History at the top of the screen to see the Commits made to the Repository.

![Done](http://i.imgur.com/xcDTqIh.jpg)

### Before Making Changes

Try to sync any changes form the repo prior to editing the files.  However, as long as your changes don't cause a conflict GFW will automatically pull changes from the repo and then sync any changes you have made.

![Sync First Done](http://i.imgur.com/kmc9dte.jpg)

### Making Changes

With the TES5Edit repository selected choose the branch you wish to update and then go to the upper right corner in GFW and click the gear icon.  Then select "Open in explorer" to view the repository contents in the Windows Explorer.  Edit the file(s) you want to make changes to using your text editor or appropriate tool of choice, then once you're done, save the file and switch back to GFW.

![Making Changes](http://i.imgur.com/GthMCDV.jpg)

Since you altered a file now GFW has a blue dot on the changes tab.

![Changes Made](http://i.imgur.com/H17aK2z.jpg)

Click the Changes tab and you will see a list of the files you have altered.

![Altered Files](http://i.imgur.com/ea1QE8n.jpg)

Click one of the files and GFW will show you the Diff for the selected file.

![Select For Diff](http://i.imgur.com/kmj2uKX.jpg)

To commit the change type something in the summary box.  Keep it brief and specific.  If you need to make a longer comment use the Description Box.  Once you have done that click Commit at the bottom.

![Commit Change](http://i.imgur.com/ZWERJzl.jpg)

Once you are done commiting all the changes the tab will be empty.

![No More Changes](http://i.imgur.com/9ulMHVs.jpg)

Once you do that the changes are only on your local copy stored on your computer.  The changes are not on the Repo yet.  Click the History Tab and you will notice the changes are in queue to be pushed to the Repo.  You can click the small dots in the commit line or you can click the circles on the right under the sync button to select specific commits.

![Sync To Repo](http://i.imgur.com/ak4DPlo.jpg)

To Sync the changes just click Sync and all the queued changes will appear on the repo.  Remember, as long as your changes don't cause a conflict GFW will automatically pull changes from the repo and then sync any changes you have made.

### Additional Changes

I'll add other instructions as needed.