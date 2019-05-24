# Overview

This software extracts the current grades from a list of courses in Canvas.  Once extracted, it sends each student a message indicating their current grade and produces a list of 'at-risk' students for the advisors.

This script works functionally independent of scale -- it doesn't really matter if one class is involved or 100. All that is needed is a Canvas account and Google Apps Script (included with G Suite).

# How does this work

Canvas has *application programming interface* (API), a mechanism where a piece of software can programmatically talk to another.  In this case, if a Canvas user account has access to the grades of students in a given course, that same user account programmatically has access to those grades.

Google Apps Scripts are programs that run within a user's Google account -- there is no need to setup a server.  However, the language supports talking to APIs, sending email, and writing to Google Spreadsheets.  This program was written in this language to keep the costs for the institution at zero.

