# Current Bugs

## SyncFusion WeekView: High Priority

Notes for this bug are commented in CalendarPage.xaml.cs beginning in line 69 and are copied below:

Switching to Week View
Current Bug on Week View: All Day Events show up as an extra day long. Should not be programmed to subtract a day in DateTime because the overall standard is that all day events are from one day at 0:0:0 to the next day at 0:0:0.
SyncFusion says this bug should be fixed in their update at the end of May 2018 so please update the NuGet package then.

https://www.syncfusion.com/forums/137099/all-day-event-rendering-as-two-days-in-week-view

## Add to My Personal Google Calendar: Low Priority

This feature currently opens the event details in the mobile device's native browser after the user logs in to their Google Account. This is fine, however, opening the event in the Google Calendar Mobile App is preferred. 

Notes for this bug are commented in CalendarEventDetails.xaml.cs beginning in line 102 and are copied below:

Currently opens event in native web browser (desktop version). This must happen because of Google/Android current bug that results in an "Event Not Found" error if the event is opened in the Google Calendar App. Once the bug is resolved, then this can be changed by replacing "render?" with "event?"

Device.OpenUri(new Uri("https://calendar.google.com/event?action=TEMPLATE&tmeid=" + eid + "&tmsrc=" + tempId));