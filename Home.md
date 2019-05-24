# Overview

This software extracts the current grades from a list of courses in Canvas.  Once extracted, it sends each student a message indicating their current grade and produces a list of 'at-risk' students for the advisors.  The message the student receives could be something like:

> This message is to inform you of your standing in select CBA courses.  As of right now, your score in FNBK3250 is 89.01. Your current grade is a(n) "B+." This score is based on the current data in Canvas.  Please contact your instructor if you have any questions. 

This message is fully customizable.  The spreadsheet generated has the following columns: Student,Course, E-Mail	Current Score, and Current Grade.

This script works functionally independent of scale -- it doesn't really matter if one class is involved or 100. All that is needed is a Canvas account and Google Apps Script (included with G Suite).  There is two versions of the script: one that checks the term id and courses against a Google Spreadsheet ("checks version"), and one that does not.  The advantage of the former is that you need not unenroll the generic Canvas account from all courses after the term ends.  The advantage of the later is that it is easier to setup.

## How does this work

Canvas has *application programming interface* (API), a mechanism where a piece of software can programmatically talk to another.  In this case, if a Canvas user account has access to the grades of students in a given course, that same user account programmatically has access to those grades.

Google Apps Scripts are programs that run within a user's Google account -- there is no need to setup a server.  However, the language supports talking to APIs, sending email, and writing to Google Spreadsheets.  This program was written in this language to keep the costs for the institution at zero.

## What you need

1. A generic Canvas account
2. A generic Google account
3. the software

A Canvas account is needed to enroll in each of the classes you wish be involved in the program. The Google account is need to run the software from within Google App Scripts.

# Steps to set this up

1. Using an admin Canvas account enroll the generic Canvas account in all courses for which you want the script to be active.
2. Log into Canvas using the generic Canvas account
3. From Account->Settings, click "New Access Token" to generate an API key for the generic account. Name the key whatever you want, but make sure to write it down.
4. Open Google Drive using the generic Google account
5. Add a Google Apps Script from "+ New, More"
6. Copy the code from this software into files named "Code.gs" and "Utility.gs" (you will have to create a file named "Utility.gs")
7. From within Google Drive, create a blank spreadsheet. Write down the url of this spreadsheet (from the address bar).  This is your "storage sheet."
8. Create a second blank spreadsheet. Write down the url of this spreadsheet (from the address bar).  This is your "danger sheet." 
9. If you are using the "checks" version of the software, create a spreadsheet listing all courses -- where in the spreadsheet does not matter.  Write down the url of this spreadsheet.

## Setting up Script properties 

The script must have the following script properties defined (set under File->Project Properties->Script Properties within the Apps Scripts editor): 

Script Property | Example
---------------------|------------- 
THRESHOLD   | 75
DOMAIN  | unomaha.edu 
MESSAGE_SUBJECT | CBA Periodic Grade Report 
CANVAS_API      | https://unomaha.instructure.com
DEVELOPER_KEY   | Developer Key From Canvas
MESSAGE_HEADER  | This message is to inform you of your standing in select CBA classes.  As of right now, your score in   
MESSAGE_FOOTER  | This score is based on the current data in Canvas.  Please contact your instructor if you have any questions. 
TERM            | 1 
COURSE_LIST     | https://docs.google.com/spreadsheets/d/1r1byAiO_6KhUSyJcVXAvTqOP0Uqw9eyQi-AIIDU7WBY/edit#gid=0
DANGER_SHEET    | https://docs.google.com/spreadsheets/d/1lM-bomPSIGyYm0Myt-T2KQXIYsAcZB3jUrUlci5H_Gk/edit#gid=0 
EMAIL_STORAGE   | https://docs.google.com/spreadsheets/d/13tdBNFECF-6nMxAMhCFwbg2m1PB1iicYNpxRopJskZM/edit#gid=0 

The "TERM" and "COURSE_LIST" properties are only necessary if you are using the "checks" version of the software.  