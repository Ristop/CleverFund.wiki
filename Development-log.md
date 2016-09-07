### Initial set up

* $ - rails new CleverFund
* $ - git init
* $ - git add -a
* $ - git commit -a -m "Initial commit"
* $ - git remote add origin https://github.com/Ristop/CleverFund.git
* $ - git push --set-upstream origin master
* $ - rails s
* $ - rails generate controller Notice index

### Aug 16 2016
1. Generated controller for notice
2. set up a super basic page template
3. Tried to get Gmail API to work ( it did not :( )

### Aug 17 2016
1. Got Gmail API working! woo! Can now get messages from email account (gmail_reader.rb)
2. Sorted out only SEB automailer messages (gmail_reader.rb)
3. Cleverfund now makes a difference between different types of mails (broneering, laekumine, väljaminek)
4. Created a notice class for holding information about the notice (Notice.rb)
5. Created a parser for different types of messages (notice_parser.rb)
6. Right now gmail_reader.rb reads all emails, sorts out sebautomailer ones and sends them to parser, parser then parses the mail accordingly and returns Notice Object to gmail_reader.rb

### Aug 19 2016
1. Removed Notice.rb from /lib because model class (app/models/notice.rb) already did all the work I needed it to do out of the box :O. Cool
2. notice_parser.rb now creates notice model and saves it to database! Just like magic!
3. Renamed files to use lowercase and _ (Because its the Ruby way..)
4. Created a view (index.html.erb) for the button to scan for new notices from Gmail API. Thing works like this:

    * /notice contains a button that goes to /notice/scan
    * /notice/scan route refers to a scan method in NoticeController
    * /scan method calls the gmail_reader.rb

5. Figured out how to view the stuff in database, rails console! Notice.all shows all the entries and Notice.delete_all well... deletes them :)

### Aug 22 2016
1. Used AJAX to query (get_notice.js) new data from Notice model and update index page.
2. Updated NoticeController with getnew method that gets new notices that are not yet queried.
3. Updated NoticeController with isupdated method that returns number of new notices that are not yet queried.
4. AJAX uses REST to query number of new notices, every 3 seconds. If there are any, it uses REST request to get that number of new messages.
5. Refactored gmail_reader.rb. User is authenicated only once and one service is needed for the queries.

### Aug 23 - 25 2016
1. Created two separate tables in index view for sorted and new notices
2. Added a date column to Notice model to store the notices epoch formatted date
3. Updated NoticeController to use two different sets of notices: sorted and new notices.
4. Refactored and commented NoticeController
5. Changed the format that the date is displayed to the view
6. Used jquery plugin tablesorter to apply sorting functionality to both of the tables.
7. Added button to every table row to sort or unsort given notice. Meaning: notice will change tables.
8. Stored the last notices data in db model AppVariable as baseline for scanning new notices.

### Aug 26 - 27 2016
1. Implemented tags feature:

    * User can now assign tags to new notices
    * User can sort notices that are tagged. Notices without a tag can not be sorted
    * Sorted notices are shown with corresponding tag
    * User can choose between preset tags.
    * Added tag column to model, new notice has an empty string tag and sorted notices must have a tag.

2. Implemented export to excel feature

    * User can export sorted notices to excel
    * Right now the export part is commented out because I need to work on the excel sheet

3. Enhanced the index view, color changes etc..

### Aug 28 2016
1. User can now add new tags.
2. Changed styling of tags, they are now in a orange container.
3. Refactored get_notices.js and renamed it to ajax_functionality.js because it now does much more than just getting notices.
4. User can now remove tags

    * Hovering on a tag will show x button and clicking on it will remove the tag
    * Added destroy method to TagController and create a route to it
5. Index page now also shows all tags and is also same place where user can remove them.
6. Excel Spreadsheet is not yet included 