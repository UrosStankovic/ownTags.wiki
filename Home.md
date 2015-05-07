# Important note: 
This application has been forked from https://github.com/fpiraneo/oclife. The main information about application can be found https://github.com/fpiraneo/oclife/wiki. This app's main purpose is tagging various documents (DOCX,PDF,XLS,...), instead of images. 

# Major changes

## Tags window
Now there is a choice between two types of view (list and grid view) within **Tags** application itself. The list view is set as default, due to app's main purpose. 

Also, now one can download, preview and delete tags directly in **Tags** interface. Preview is available only for images and PDFs (Figure 3). _Delete tag_ opens new popup dispalying all the tags of a chosen file, so one can choose tags to delete and confirm (Figure 4).

<img src="https://github.com/UrosStankovic/ownTags/blob/master/docs/images/slika22.png" width="700px" />

_Figure 1: List view_

<img src="https://github.com/UrosStankovic/ownTags/blob/master/docs/images/slica.png" width="700px" />

_Figure 2: Grid view_

<img src="https://github.com/UrosStankovic/ownTags/blob/master/docs/images/pdf.png" width="700px" />

_Figure 3: Preview PDF_

<img src="https://github.com/UrosStankovic/ownTags/blob/master/docs/images/delete.png" width="700px" />

_Figure 4: Delete tags_

## Information

Instead of _Informations_ (uncountable), in the Files window, the option has been renamed into more descriptive _Tag_. Upon clicking on it, the **Information** window appears with the small changes.

EXIF is deleted, and the popup window is a bit shorter.

When one wants to append a new tag or rename an existing tag, but the name already exists, alert comes out (Figure 5)

Also, tags are case-insensitive, "al" and "AL" are the same (Picure 6).

<img src="https://github.com/UrosStankovic/ownTags/blob/master/docs/images/slika1.png" width="700px" />

_Figure 5:Information window_


<img src="https://github.com/UrosStankovic/ownTags/blob/master/docs/images/menjanje.png" width="700px" />

_Figure 6:Case-insensitive_

# Minor changes

* Application now works in the Internet Explorer, the previous one wasn't showing the Tag app. window correctly.
* The bug is fixed when the tag is deleted. The Information popup window was showing id from the deleted tag, because the tag hasn't been removed from the database correctly.
* Serbian translation added (Latin and cyrillic).
* The owner of the tag can now change tag ownership. The original app only allows admin to do that.
* The bug is fixed when a new tag is added and the root is not selected. The original app was showing changes only upon manual refresh.
* Added and-or search option.
* Faster search speed with memcache.
* Fixed user's permissions. 
