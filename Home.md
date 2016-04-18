This guide will explain how to use the various features of the World Travel Database program. Most interactions with the program are through the web interface and are thus very similar between operating systems.

The Java Runtime Environment must be installed, preferably version 8u73 or above.

General Use
-------------

### Pre-existing Admin Account
1. For your convenience, an Admin account is automatically created with example travelogues. You may delete these if you wish to use the admin account for your logs.
2. The default login is username: **admin**, password: **travel**

### Accessing the Interface
1. Point your browser to <http://localhost:8080>
2. This is the **Main Page**, or the Home Page.
3. It is the landing page for the web interface for the server, almost all interactions will go through this interface.

Travelogues
-------------

All interactions with your travelogues in this section require you to:

1. Log In.
2. Navigate to the to **Main Page**.

### Adding a Travelogue
1. Click the *Create Travelogue* button.
2. Fill in the *Log Content* box with the text of your travelogue. You can enter at most 10,000 characters. If you exceed this count, form submission will fail and the field will turn red.
    * Optionally, add either date, or both date and time to the log. The date is in the format *mm/dd/yyyy*. The time is in the format *hh:mm*.
3. Click the *Create* button to submit the travelogue.

### Adding Images to a Travelogue
1. Click on the gear icon in the upper right corner of the travelogue you want to add images to.
2. Click *Add Pictures* to open the Upload Image form.
3. Click the *Choose File* button, and select the file you want to upload.
4. Click the *Add Images* button to add the image to your travelogue.
5. You may have to refresh to see your changes.

### Editing the Content of a Travelogue
1. Click on the gear icon in the upper right corner of the travelogue you want to edit.
2. Click *Edit Content* to begin editing the travelogue’s content.
3. Edit the content inside the text box.
4. Click the *Save* button to apply the edit to your travelogue.
5. You may have to refresh to see your changes.

### Sharing a Travelogue
1. Click on the gear icon in the upper right corner of the travelogue you want to edit.
2. Click *Share* to create a link to the travelogue. After a short amount of time, a message will pop up containing the link.
3. Copy the link from the message. This link can be used by anybody to view your log without having to log in.

### Removing Images From a Travelogue
1. Click on the gear icon in the upper right corner of the travelogue you want to remove images from.
2. Click *Remove Pictures* to begin removing images from the travelogue.
3. All of the images for this travelogue will have a white X overlayed on them. Click the X to delete the image.
4. When you are done deleting images, click on the gear icon again, and choose *Stop Removing Pictures*.
5. You may have to refresh to see your changes.


### Adding / Changing the Location of a Travelogue
1. You can optionally create or change the location of your travelogue, to show where the visit was located.
2. Click on the gear icon in the upper right corner of the travelogue you want to edit.
3. Click *Edit Location* to begin editing the travelogue’s location.
4. You can now click a point on the map to place a new marker, or drag an existing marker to change the position.
5. You can edit the name of the location via the textbox "Location Name". If you check the checkbox "Share this location with other users", others can see and copy this location.
6. You can also choose from publicly available preset locations. Click on the dropdown next to "Use a Preset Location". When you select an option, the location will change. This will overwrite any changes you have made to the location.
7. When you are done, click the "Save Location" button.
8. You may have to refresh to see your changes.

### Removing the location From a Travelogue
1. Click on the gear icon in the upper right corner of the travelogue you want to remove images from.
2. Click *Remove Location* to begin remove the location associated with the travelogue.
3. A prompt will show up, asking you if you want to delete the location for the travelogue. Press *OK* if you want to delete it, or *Cancel* if you don’t want to delete it.
4. You may have to refresh to see your changes.

### Deleting a Travelogue
1. Click on the gear icon in the upper right corner of the travelogue you want to delete.
2. Click *Delete* to prompt for deleting the travelogue.
3. A prompt will show up, asking you if you want to remove the travelogue. Press *OK* if you want to delete it, or *Cancel* if you don’t want to delete it.
4. If you click *OK*, the location will be disassociated from the travelogue.
5. You may have to refresh to see your changes.

Attractions
--------------

### Adding an attraction
1. To Add an attraction to a travelogue, fill out the fields: Add the name of the attraction in the first field, click a star representing the number of stars you rate it, optionally add comments in the comments box, and chose a type for the attraction using the dropdown menu.
2. Click the *Plus* button to create the attraction.
3. You may have to refresh to see your changes.

### Editing an attraction
1. To edit the name of an attraction, click on the existing name, make your changes, and press the *Enter or Return* key.
2. To edit the rating of an attraction, click on the star representing your rating. For example, to rate an attraction 1 star, click on the first star.
3. To change the comment of an attraction, click on the existing comment, make your changes, and click elsewhere on the page to apply your changes.
4. To change the type of an attraction, click on the existing type, then chose your desired type from the dropdown menu.

### Deleting an attraction
1. To delete an attraction, click on the red *X* button on the right of the attraction.

Administration
----------------

### Viewing Users and User Log Usage
1. On the menu bar, click on "User List".
2. This list shows the registered users, and how many travelogues they have created.

### Stopping the Server
1. While the server is running, a Taskbar icon will be created, the image of a globe.
2. Right-click the icon, and click on *Exit*, and the server will be stopped.
3. The web interface will not work properly when the server is closed.

### Backing up the Server
1. To back up the server, first stop the server.
2. Open the installation directory.
3. Copy the file **worldtravel.db** to another backup location for safekeeping. This file contains all users and travelogues.
4. (Optional) If you modified it, copy the file **worldtravel.properties** to your backup location. This file contains the configuration for the server.
5. The *img* folder in the installation directory contains any images ever uploaded as part of a travelogue. As there are many files inside, you may wish to *zip* them up. To zip the images, right click the *img* folder, choose *Send to -&gt; Compressed (zipped) folder*. Press *Enter* to finish naming the folder, then move it to your backup location.

### Restoring the Server from a Backup

1. To restore the server from a backup, copy your **worldtravel.db** and **worldtravel.properties** files into the same directory as the *jar* file.
2. Open the zipped image folder, and copy the *img* directory inside to be in the same directory as the *jar* file.
