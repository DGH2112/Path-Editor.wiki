<h2>Overview</h2>

![](https://github.com/DGH2112/Path-Editor/blob/Development/images/PathEditor.gif)

This is a simple application for editing your system and user paths on Windows. I managed to lunch my paths when installing an old version of Delphi 5 and C++ Builder 5 and found editing paths through the Windows interface painful. I also needed to refresh my C++ Builder knowledge as I've not actually done much in quite a few years so this gave me the perfect opportunity to solve one issue and re-learn C++ Builder. I'm sure there are alternatives on the internet but where would the fun be in that.

<h2>Usage</h2>

It will be no surprise to those of you who use RAD Studio that the design of this application is very similar to that of the library Path Editor in RAD Studio. I think the way that's handled is excellent, therefore I borrowed the idea. Note: To change the system path you need to be either an administrator or run the path editor as an administrator.

<h3>User Profiles</h3>

This aspect of the application needs some work however it provides a list of user profiles from which you can select view and/or edit the user's path. At the moment it looks for a read/write key <code>Volatile Environment</code> under the user profiles to detect user profiles. To me, it seemed the obvious place to look for the user's name but this is not the case as it only exists if the user is logged in. I'm looking at other ways of doing this.

<h3>Tabs</h3>

There are two tabs for editing paths. The first is the System Path and this will be read-only unless you are an administrator or you run the application as the administrator. The second tab provides the User Path for the selected user profile but can be changed to other users if available (currently logged on - see User Profiles above).

<h3>Path List</h3>

The path list is a read-only list of the individual paths that make up either the system or user path. A greyed-out path indicates that it is not a valid path on your system (environment variables are expanded). Double-clicking on an item in the list will place it in the edit control.

<h3>Update</h3>

If the path information is changed, this button will become available in order for you to save the changes back to the specific path. Note: changes to the paths will NOT automatically be committed on closing the application - you need to Update the path to commit the changes.

<h3>Move</h3>

This method is only available if you have permission to edit the system path and the user path and it allows you to select a path from the list and move it to the bottom of the other list, i.e. from the system path to the user path or the other way around.

<h3>Replace</h3>

This button allows you to replace the currently selected path in the list with the path in the path edit control.

<h3>Add</h3>

This button allows you to add the path in the edit control to the bottom of the path list.

<h3>Delete</h3>

This button will delete the selected path in the list.

<h3>Browse</h3>

Browse allows you to browse your system for a directory which will then be placed in the path edit control.

<h3>Up / Down</h3>

These buttons will move the selected path in the list up or down the order.
