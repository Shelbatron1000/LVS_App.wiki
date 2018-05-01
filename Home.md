# Welcome to LVS Connect!

![LVS Connect Home](https://drive.google.com/file/d/18rkOYDEiZJcAPGLMVnBf_siJOi8Zoc6B/view?usp=sharing)

## Introduction
> The purpose of this project will be to develop a cross platform mobile application for Lee Virtual School (LVS). The mobile app will act as a hub for all things LVS. The goal is to have a centralized location for information and resources. The project will be developed for both iOS and Android mobile platforms. Users on these platforms will utilize the app to apply to be a student of LVS, track their attendance, view a calendar of events and more. While using secure protocols this app will communicate with databases hosted by LVS to allow in app functionality as opposed to just a shell of a mobile web page. The goal of this project is to create a mobile app that teachers and students alike will gladly utilize.

## More Information
Please view the Documents folder to view the Software Design Document and more information.

## For the Developers
After cloning or downloading the repository, make sure to add the needed Google API code before deployment. The API Keys and other necessary information is unique to each Calendar and Sheet. The following needs to be edited before deployment:

**CalendarPage.xaml.cs - line 12**

Calendar myCalendar = new Calendar("API_KEY_HERE", "APP_NAME_HERE", "CALENDAR_ID_HERE");

**TeacherInfo.cs - line 58 and 59**

ApiKey = "API_KEY_HERE",
ApplicationName = "APP_NAME_HERE"

**TeacherInfo.cs - line 61**

string spreadSheetID = "SPREADSHEET_ID_HERE";

**Step4.xaml.CS  line 21 and 22**

string address = "ADDRESS_HERE";
string key = "KEY_HERE";

## Current Bugs

**1. SyncFusion WeekView: High Priority**

Notes for this bug are commented in CalendarPage.xaml.cs beginning in line 69 and are copied below:

Switching to Week View
Current Bug on Week View: All Day Events show up as an extra day long. Should not be programmed to subtract a day in DateTime because the overall standard is that all day events are from one day at 0:0:0 to the next day at 0:0:0.
SyncFusion says this bug should be fixed in their update at the end of May 2018 so please update the NuGet package then.

https://www.syncfusion.com/forums/137099/all-day-event-rendering-as-two-days-in-week-view

**2. Add to My Personal Google Calendar: Low Priority**

This feature currently opens the event details in the mobile device's native browser after the user logs in to their Google Account. This is fine, however, opening the event in the Google Calendar Mobile App is preferred. 

Notes for this bug are commented in CalendarEventDetails.xaml.cs beginning in line 102 and are copied below:

Currently opens event in native web browser (desktop version). This must happen because of Google/Android current bug that results in an "Event Not Found" error if the event is opened in the Google Calendar App. Once the bug is resolved, then this can be changed by replacing "render?" with "event?"

Device.OpenUri(new Uri("https://calendar.google.com/event?action=TEMPLATE&tmeid=" + eid + "&tmsrc=" + tempId));

## Notes

If you are adding an attachment to a Google Calendar Event, please make sure the attachment is open to the public so that those using the mobile app can view it. Instructions to do so can be found in the "Share an Attachment" document in the Documents folder.

