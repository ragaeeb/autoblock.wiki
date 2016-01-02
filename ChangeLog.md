# v4.3.0.0:
* If messages come in before the app is initialized they are automatically deleted #239
* Share action no longer seems to be working #240

# v4.2.0.0:
* Can't check the move to spam #231
* Cannot block keywords from Conversations tab #232
* On first launch tutorials from the Logs pane show up even though the user is in the Conversations tab #233
* Don't unnecessarily load the Logs tab if the user chooses to start at the Conversations tab #234
* Keywords are not refreshed when blocked from the Conversations tab #235
* Don't persist selected account in main settings file #236
* Once the user purchases a good they cannot seem to turn it off #237
* Refresh purchases when Error Recovery is triggered #238

# v4.0.0.0:
* General code cleanup and refactoring #65
* Implement setting so that keywords aren't always parsed #76
* On first launch start at the Conversations tab #138
* Implement logging utility #150
* Use DatabaseHelper to optimize query callbacks #173
* Add Keyword disappears if the user remains in any of the tutorial toasts #187
* Enable touch-sensitive keyboard scrolling on Passport #188
* Use requestExit() after database restore instead of quit() #191
* Integrate with new Canada Inc library #196
* Integrate new bug reporting feature #199
* Integrate new interactive tutorial feature #200
* Implement jump to top and bottom actions #201
* Show when the user goes offline #203
* Refactor constants #204
* Use a more secure random number generator during database syncing #205
* Don't create HTTP requests manually #206
* Clean up logging #207
* Implement JSON based response during database syncing #208
* Keep the 'Add Keywords' control for longer period of time #209
* Implement reported keywords #210
* Implement encrypted database during syncing #211
* Compress images #212
* Messages timestamps are always rendering as time values #213
* Once the search field is dismissed the search results are not reset #214
* Cannot search the message body in the logs pane #215
* Searching for an empty string returned no results #216
* Support searching for more than 2 characters #217
* Integrate Clear Cache icon #218
* Change the default days to fetch to 3 instead of 7 #219
* Show toast when existing purchases are restored #220
* Show toast when new purchase is made #221
* Attempting to purchase in-app purchases can destabilize app #222
* German localization #223
* Arabic localization #224
* French localization #225
* Indonesian localization #226
* Russian localization #227
* Spanish localization #228
* Turkish localization #229
* Thai localization #230

v3.7.0.0:

* Issue 180  Database access attempted before setup is complete
* Issue 181  Insertion failure
* Issue 182  Element picker page complains about reporter when launched from a card
* Issue 183  Release memory when card is pooled
* Issue 184  Allow suppressing tutorials
* Issue 185  Toasts that block the UI thread can put app in a bad state
* Issue 186  Grey text on white background in older 10.2.1 OS builds

# v3.6.0.0:
* Issue 142  Blocking spammers from hub not working.
* Issue 144  Under conversations, unable to select anything except WORK account
* Issue 145  stuck on permissions not fully given message
* Issue 146  Error during self-exclude logic
* Issue 152  Log user events
* Issue 153  Use custom tutorial toasts
* Issue 154  Show permission toasts in a custom control
* Issue 155  Warn user if they disable the Phone permissions
* Issue 156  Add divider between checkboxes and label in Settings page
* Issue 157  Disable Search and Delete actions if lists are empty
* Issue 158  Changing Days to Fetch slider doesn't seem to reload the list elements
* Issue 160  Malformed database queries attempt to be ran after restore
* Issue 161  Implement test harness
* Issue 162  Inserting a large amount of keywords can fail insertion
* Issue 164  Improve spam address server sync flow
* Issue 165  Suggest to user to clear long logs to decrease startup time
* Issue 167  Change all system toasts to custom toasts
* Issue 170  Place Optimize action on the bottom bar in Settings page
* Issue 171  Add support for Classic
* Issue 172  If user has no elements in the blocked list Sync does not work
* Issue 175  Conversations and keywords tab title bar text is black in 10.2.1
* Issue 176 Possible to input empty entries into the keywords table
* Issue 177  Scene cover is trying to do database lookups before app set is set up

v3.4.0.0:
* Issue 82  Allow setting to enable parsing 3 letter keywords
* Issue 139  Implement option to remove punctuation before keyword parsing
* Issue 140  Auto-trigger multiselect mode in keywords pane

v3.3.0.0:
* Issue 13  Add new assets
* Issue 17  Integrate call blocking feature
* Issue 89  Do not allow any read/write operations on UI until the database is created
* Issue 92  Show a spinner slider when the database is still being set up
* Issue 94  Let the service tell the UI when it is ready
* Issue 126  Implement error recovery
* Issue 127  Setup code is doing a lot of unnecessary i/o
* Issue 129  Implement in-app review feature
* Issue 131  Change all replacement insertions with ignores
* Issue 132  Some spammers do not specify a valid email address and a blank email address fails insertion
* Issue 133  Do not allow null or empty strings into keywords or addresses database
* Issue 134  Don't allow empty addresses to be selected in conversations tab
* Issue 135  Implement recovery of corrupted databases

v3.0.0.0:
* Issue 32 	Add-On?: Feature: Scan sender name & address for keywords
* Issue 43 	Add-on?: Move spam to the Trash folder instead of permanent deletion
* Issue 44 	Enhancement? Use a slide-out menu for "Add Keywords" instead of toast
* Issue 68 	Transaction fails if you try to insert to the database too many items
* Issue 71 	Syncing fails if the user has a large local database
* Issue 73 	Feature? Allow user to freely enter any keywords they wish without restrictions
* Issue 81 	Enhancement?: Group keyword picker and reported spammers list
* Issue 83 	Feature? Implement search field in the Blocked tab
* Issue 84 	Feature? Implement Search field in Keywords tab
* Issue 85 	Feature? Implement search field in the Logs tab
* Issue 90 	Remove Select All action from element picker screen
* Issue 91 	Look up using third index for message ID when invoked
* Issue 93 	Monitor the file system to determine when the database file is created instead of using a timer
* Issue 95 	Enhancement? When the user submits a bug report, copy the bug ID to the clipboard
* Issue 96 	Improve logging
* Issue 97 	Performance? Don't refresh UI on unnecessary persistent storage updates
* Issue 98 	Integrate with tutorial API
* Issue 100 	The "Block" action enabled state is not reset after a block happens and the user switches the account dropdown
* Issue 101 	Feature?: Allow user to enter text when submitting logs
* Issue 103 	Feature? Implement setting to let user choose default tab
* Issue 104 	Text with newline characters show up incorrectly in the logs screen
* Issue 105 	Feature?: Exclude common words from showing up in the keyword parsing
* Issue 107 	Validate email address before adding it
* Issue 109 	Add icon to Update action
* Issue 110 	Reuse progress bar when user is submitting logs
* Issue 111 	If the user does not have any elements in the blocked list and they try to update it doesn't work
* Issue 112 	Performance? Use new optimized syncing when updating with server to minimize device data
* Issue 114 	Enhancement?: Long addresses and keywords get truncated in the picker page
* Issue 116 	Feature? Implement backup & restore
* Issue 117 	Enhancement? Merge the Add Email Address and Add SMS Sender flows into one
* Issue 118 	Feature? Implement database optimizer
* Issue 119 	UI behaves unexpectedly if the database is being prepared on first launch
* Issue 120 	After the last message is blocked from an account in the Conversations tab, the empty placeholder doesn't show up
* Issue 121 	Enhancement? Trigger multiselect mode when a blocked address is tapped in Blocked tab
* Issue 122 	Enhancement? Group keywords by first character in Keywords tab
* Issue 124 	Scroll Logs pane list to the beginning when a new message is blocked
* Issue 125 	Manual keyword addition capitalizes first letter automatically

v2.7.0.0:
* Issue	65 	General code cleanup and refactoring
* Issue	73 	Allow user to freely enter any keywords they wish without restrictions
* Issue	74 	Implement better bug-reporting
* Issue	75 	Bug reports are not being prepared when database transactions failed
* Issue	77 	App sometimes shows blank addresses being blocked when invoked via Share Framework through BlackBerry? Hub
* Issue	78 	Log file name should be based on the process type
* Issue	79 	Clean up database on first launch
* Issue	80 	App keeps showing successful toast even when transactions fail

v2.5.1.0:
* Issue 69 	Keyword lookups are still being processed after logged transactions
* Issue 70 	Allow turning on verbose logging

v2.5.0.0:
* Issue 60 	10-letter keywords do not get added
* Issue 61 	Lookups are case sensitive
* Issue 62 	Show download progress for Update
* Issue 63 	Show prompt when performing updates
* Issue 64 	Keywords list and Blocked Senders list can take a while to render if you scroll really fast
* Issue 65 	General code cleanup and refactoring
* Issue 66 	Blocked tab was loading by default
* Issue 67 	Implement diagnostic reporting

v2.3.0.0:
* Issue 51 	Automatically delete an email once it has been tagged as spam in the UI
* Issue 52 	4-letter keywords do not work
* Issue 53 	Implement setting to toggle whether to skip contact list check or not
* Issue 54 	If there are no blocked senders and only a single keyword is added, then the app starts deleting random emails
* Issue 55 	Keywords matching is not implemented for SMS messages
* Issue 56 	Dismiss Add Keywords toast on touch
* Issue 57 	Prompt user to see video tutorial
* Issue 58 	Spam list update picker takes a long time to render addresses if you scroll really fast

v2.1.0.0:
* Issue 45 	Keywords Picker page always shows up after block action
* Issue 47 	Quitting app while messages are loading greys out app icon
* Issue 48 	Add icons for all toasts
* Issue 49 	Implement BBM Channel link

v2.0.0.0:
* Issue 1 	Integrate app with Canada Inc Library
* Issue 14 	Add sharing functionality for spam list
* Issue 16 	Use a single MessageManager? instead of 1 per account.
* Issue 18 	Use custom freeform TitleBar? to give more real-estate for scrolling the message list
* Issue 19 	Implement log sheet
* Issue 20 	Implement keyword filtering algorithm
* Issue 22 	Add tutorials to help users understand all the features
* Issue 24 	Add as share invocation target
* Issue 25 	Change root to be a TabbedPane?
* Issue 26 	Add as plaint-text Share invoke target
* Issue 27 	Update assets
* Issue 29 	Use a database for lookups instead of data structure
* Issue 33 	blocks mail not in list
* Issue 35 	Add time limit restriction for loading messages
* Issue 36 	Make the account picker dropdown persistent
* Issue 37 	Make app Q10/Q5 friendly
* Issue 38 	Use multiselect mode for list selections instead of tapping one by one
* Issue 39 	Add whitelist contacts setting
* Issue 41 	Changing accounts while messages are loading causes progress bar flickering
* Issue 42 	Implement headless service

v1.5.1.0:
* Issue 21 : If user had more than 1 entry in the blocked list, spammers could not be unblocked.

v1.5.0.1:
* Issue #1 : Integrate app with Canada Inc Library.
* Issue #2 : App does not always match the spammer if the BB10 OS appends a 1 in front of the number.
* Issue #3 : Assets need to be loaded asynchronously.
* Issue #4 : New feature: Support for emails and multiple accounts.
* Issue #5 : Remove animations setting
 Issue #6 : Remove the "Active Mode" and always turn on spam blocking upon
startup. Remove "active" state from cover.
* Issue #8 : Add bug-report.
* Issue #9 : Validate permissions.
* Issue #10 : Lag when trying to fetch SMS conversations.
* Issue #11 : Switch to a faster lookup data structure.
* Issue #12 : Software engineering: Restructure UI and model relationship. Pngcrush images.
* Issue 15 : Maintain global blocked count.
* Bug reports is now integrated into the app.
* Battery saving by only animating arrows on startup.

v1.1.0.1:
* Critical Bug-fix: App would not be blocking messages when backgrounded (when LCD was off).
* Refactor in design and performance improvements to decrease startup time.
* Bug-fix: Contacts with no avatars would not show up properly in list. -Live tile cover UI refresh.

v1.0.0.1 (Initial release):
* Animation toggling, monitor on startup settings.
* Arrow animation when monitoring.
* Spam sender selection only on existing messages.
* Support for Q10 and Z10.
* Live tile cover shows number of blocked messages so far.