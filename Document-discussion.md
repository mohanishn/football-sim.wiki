Requirements
Short vision:
1. Create a script which let users add text to a webpage.
2. The script lets the user save the current state of the script to file in disk so it can be loaded later.
3. The script lets users select text and add comment. <text-id, start-position, end-position> -> comment.
4. The script lets users create trees of comments. Step 3 can be repeated for text in comments too.
5. All comments are collapsed. Any text which has comments is highlighted. On clicking a highlited text top level comments pop up. And the process repeats. On clicking a highlighted text within the comment and new layer of comments pop up. User must then close every comment box after edits. 
6. Script lets users set their names. They are only allowed to modify comments created under their own names.

Long vision:
1. On a webpage user can select any text and add comment. Script must be able to find the dom element the text was part of and create entry (<dom-id>, <start-position>, <end-position>) -> <comment> and store in a local db.
2. We would want to do the short vision on any webpage using greasemonkey script. We can keep data in s3 or dynamodb based weburl in question. On activation of greasemonkey script prompt the user for name first.
3. Use optimistic locking for conflict resolution. On conflict ask the user to open the page again in new tab and copy their comments. 