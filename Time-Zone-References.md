Throughout the Zamenhof platform, there are four different time zone references:

1. Administrator (main school administrator **&** Advisor)
2. Student
3. Teacher
4. <a href="https://time.is/GMT" target="_blank">GMT</a>

Below, we indicated the time zone reference for each page.<br>
The pages are grouped by sections: Dashboard, Workroom, Reports and Call-back.

*** 

# Section 1: Dashboard

## Admin dashboard - Teacher schedule view<br>
**URL:** `~/admin/#` or `~/advisor/#`<br>
**Timezone:** Administrator<br>
**Access:** Select a teacher from the teachers' drop down boxes, tick the check box and click proceed - [screencast](https://www.youtube.com/watch?v=v35UhabkKsI)<br><br>
The default teacher's schedule view is according to the administrator's timezone account settings.
You can view the schedule according to a different time zone by changing the "time zone" drop down on the dashboard.
![](https://content.screencast.com/users/nouxious/folders/Snagit/media/224c0275-a784-4b8d-8e5c-28cdfd16b8b1/2018-09-21_13-22-58.png)

## Admin dashboard - Student schedule view (Panel)<br>
**URL:** `~/admin/#` or `~/advisor/#`<br>
**Timezone:** Student<br>
**Access:** Select a student from the students' search box and click **Panel** - [screencast](https://www.youtube.com/watch?v=oA1YpjmV0oo)<br><br>
The student schedule view is according to the student time zone. It can be changed from the "time zone" drop down on the dashboard. 

## Order Email<br>
**URL:** `~/admin/student_schedule.php` or `~/advisor/student_schedule.php`<br>
**Timezone:** Student<br>
**Access:** Select a student from the student search box and click the **Order Email** button.<br><br>
The order email is showing the schedule of the last registered package according to the student time zone.

## Create package - 1-on-1<br>
**URL:** `~/admin/addEditPackage.php` or `~/advisor/addEditPackage.php`<br>
**Timezone:** Student<br>
**Access:** Select a student from the student search box and click the **1-on-1** button.<br><br>
The package registration page is showing the schedule according to the student time zone.

## Create group<br>
**URL:** `~/admin/addeditgroup.php` or `~/advisor/addeditgroup.php`<br>
**Timezone:** Administrator<br>
**Access:** Click the **Group** button.<br><br>
The virtual classroom registration page is showing the schedule according to the administrator time zone.

# Section 2: Workroom

## Live lessons<br>
**URL:** `~/admin/teacherhome.php` or `~/advisor/teacherhome.php`<br>
**Timezone:** Administrator<br>
**Access:** From the workroom menu, select **Live lessons**<br><br>
On the live lessons page, the lessons are listed in chronological order according to the administrator's time zone. It can't be changed unless you change the administrator account settings from the main setup page `~/settings/setup`. 

## Global Attendance Report<br>
**URL:** `~/admin/attendance.php` or `~/advisor/attendance.php`<br>
**Timezone:** Administrator<br>
**Access:** From the workroom menu, select **Attendance**<br><br>
On the attendance page, the lessons are listed according to the time filter and the administrator's time zone. It can't be changed unless you change the administrator account settings from the main setup page `~/settings/setup`.<br>
Note that you can also view the attendance report per group, per student and per package.
* Per group: select a group from the group search box and click the **attendance** button.
* Per student: select a student from the student search box and click the **attendance** button.
* Per package: type the package ID in the package search box and click the **attendance** button.

## Teacher Application Page (availability)<br>
**URL:** `~school/hire.php`<br>
**Timezone:** Administrator and Teacher<br>
**Access:** Workroom / Teacher applications / Availability column / view<br><br>
You can view the availability of an applicant according to the teacher's or the administrator's time zone by clicking on the respective radio box.

# Section 3: Reports

## Work order reports<br>
**URL:** `~/school/report_simplified.php` or `~/school/report_detailed.php`<br>
**Timezone:** GMT<br>
**Access:** From the Reports menu, select the work orders<br><br>
The work orders and the downloadable report files are according to GMT.<br>
Keep in mind that GMT is not always London time. 

# Section 4: Call-back

## Call-back page <br>
**URL:** `~/evaluator`<br>
**Timezone:** Administrator<br>
**Access:** Select a teacher, tick the check box and click proceed - [screencast](https://www.youtube.com/watch?v=B8cyKtPPvP0)<br><br>
The call-back page is according to the administrator's time zone. It can't be changed unless you change the administrator account settings from the main setup page `~/settings/setup`.
