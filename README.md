Bug name: Tasks disappear or are invisible
When users added tasks or refreshed the page, the counter updated but no tasks appeared. 
This happened because the app was trying to show tasks before they had finished loading from storage.
The fix was to make the task loading process happen immediately and re-render the list right after loading so tasks always display correctly.


Bug name: Filter buttons don’t actually filter
The filter buttons changed color when clicked but didn’t change which tasks were shown. 
This happened because the code never refreshed the list after a filter was selected.
The fix was to call the function that redraws the list each time a filter button is clicked.

Bug name: Empty state message not showing correctly
When there were no tasks, the “No tasks yet” message sometimes didn’t appear at all. 
The issue was caused by invalid HTML that some browsers ignored. The fix was to use proper list markup so the message displays consistently.

Bug name: Extra spacing between tasks
There was unnecessary space between task items because of how they were joined together in the code. 
The fix was to remove the extra spaces when combining task items so the list looks clean and aligned.
