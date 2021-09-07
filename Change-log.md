**timed-grid-list.fieldplugin.zip** version 2.0.0

1. Added integer values for `type` - the `type` parameter can now take integer values to determine the number of columns that will be displayed on a screen.
1. Added `page-rows` parameter -  this takes an integer which determines the number of rows to be displayed per page.
1. Improved support for tests with long choice lists including better paging and support for unlimited number of choices.* 
1. Improved support for pausing tests. Test stays paused when swiping to and from the screen.
1. Removed the continuity functionality - you can now manage this using the `page-rows` parameter to manage the number of rows on this page. 
1. Minor bug fixes.

*Within [performance limits](https://docs.surveycto.com/02-designing-forms/05-performance-and-debugging/03.performance.html).

***

**timed-grid-list.fieldplugin.zip** version 1.10.29

1. Added text resizing - the labels for grid buttons will resize to fill the button to prevent overflow. This is useful for long words.
1. Improved _Test complete_ button - the button now advances you to the next field when clicked.
1. Improved positioning of modals ("pop-up messages") in screens with long labels or those using the plug-in in a field list. The modal is anchored relative to the grid rather than the full screen.
1. Improved process flow when ending a test - when timer runs out, a pop up modal provides instructions on what to do next.

***

**timed-grid-list.fieldplugin.zip** version 1.10.11

1. Added the option to automatically advance to the next field if the first 'x' items (value of `end-after`) are incorrect. See the improvements to the `strict` parameter for more details.
1. Added a new `finish` parameter - This allows for greater control of what happens when the test ends early using the finish button.
 See the `finish` parameter for details.
1. Improved appearance of buttons for different states - Buttons now have a different appearance depending the state of the subtask. 
   1. Grayed out and unselectable before the subtask begins, when paused, and when complete.
   1. When selecting the last attempted item, only the valid selections are available for selection, with all other buttons grayed out and unselectable.
1. Improved appearance of pop-ups - Now transparent so there is better visual continuity. The user can see the subtask in the background but can only interact with the pop-up.
1. Removed the button overlay around the next and back buttons on some Android devices.

***

**timed-grid-list.fieldplugin.zip** version 1.6.16

1. Replaced "Start" with play button.
1. Replaced "Start button" color from green to blue.
1. Replaced "Finish" with checkmark.
1. Added "pause" symbol.
1. Replaced "Back" and "Next" with icons.
1. Added metadata information for correct and unattempted items.
1. Added the selected items as answers for the field like normal select_multiple field. 
1. Fixed bug that would change metadata when the finish button is clicked on return to the field.
1. Hide finish button when test is complete.
1. Timer continues running when you move away from the field if the test is not complete.

***

**timed-grid-list.fieldplugin.zip** version 1.5.1

1. first release.