### Summary
1. Student (user) registration.
2. Empty virtual classroom (scaffold).
3. Student scheduling.
4. Student rescheduling (postpone).
5. Student schedule view.
6. Attendance data reports.

## 1. Student (user) registration.
**URL:** https://languagepanel.com/api/newstudent  

**Input parameters:**
* Key (your key is available from the Developers(API) page of the main school administrator account)
* fname (first name)
* lname (last name - optional)
* email (optional)
* Timezone (student time zone)
* Ext_studentid (optional)

**Output parameters:**
* status
* studentid

Response data is provided in in [JWT format](https://jwt.io/).

## 2. Empty virtual classroom (scaffold).
**URL:** https://languagepanel.com/api/available-class  

**Input parameters:**<br>
* key
* studentid (Zamenhof student id)
* studentid_type (parameter added to define what kind of studentid, vales - ext and null)
* courseid (Zamenhof courseid - sample data tabulated below)
* moduleid (zamehof moduleid - sample data tabulated below )
* contentid_type  (New parameter. Possible values are 'ext' or <blank>)
* start (formatting : YYYY-mm-dd HH:ii  - according to student timezone)
* count (to limit the result)

**Output fields:**<br>
```php
array{
  classid // Zamenhof class id - this will be required to book or rebook classes further
  classdate // class date and time in YYYY-mm-dd HH:ii format in student timezone
  duration // class duration
  Teacherid // Zamenhof teacherid
  tname // teacher name
  resume // teacher resume
  Groupid // Zamenhof group id
  livelessonid // Zamenhof lesson id
  title // lesson title
  students // total students booked in that slot for that class
  timezone // student timezone 
}
```
The output is in array because there can be multiple results.

## 3. Student scheduling.
**URL:** https://languagepanel.com/api/book-class  

**Input parameters:**
* key
* studentid (Zamenhof student id)
* studentid_type (parameter added to define what kind of studentid, vales - ext and null)
* classid (Zamenhof class id - should be available from 2nd API as mentioned above)

**Output parameters**
```php
status
package array{
packageid // Zamenhof package reference id - optional)
date // as per student time zone
time // as per student timezone
timezone // student timezone
cassid // booked class id
studentid
students // count of students in the class
}
```

When called, the API will either return the booking confirmation with some package details, or in case of error, will return the error message, all in [JWT format](https://jwt.io/).

If the booking is successful, the package trace can be viewed from the student or the group in admin.zamenhof.net/login dashboard.

## 4. Student rescheduling (postpone).
**URL:** https://languagepanel.com/api/rebook-class  

**Input parameters:**
* studentid (Zamenhof student id)
* studentid_type (parameter added to define what kind of studentid, vales - ext and null)
* classid (existing class id - after booking the initial class - Zamenhof class id)
* newclassid (to be class id - Zamenhof clas id)

**Final input parameters:**
* packageid
* date (new date - according to student timezone)
* time (new time - according to student timezone)
* timezone (student timezone)
* classid (new booked classid)
* studentid
* students (count of students in the class)

**classid** and **newclassid** should match and should be in the future date.

classid is the one where you initially booked the student
newclassid is the one where you want to shift the class of the student to rebook or postpone the class. This neclassid can be found from the available class API.

## 5. Student schedule view.
**URL:** https://languagepanel.com/api/list-book-class  

**Initial input parameters:**
* key
* studentid (Zamenhof student id)
* studentid_type (parameter added to define what kind of studentid, vales - ext and null)
* start (date and time according to student timezone in YYYY-mm-dd HH:ii format)
* count (limit the output result)

**Final output parameters** (in an array):
```php
array{
classid // the class identification number as on booked
classtime // class date time as student timezone
studentid // Zamenhof studentid
packageid // our reference - optional
groupid // the group identification number)
livelessonid // lesson identification in Zamenhof side
teacherid // teacher  identification in Zamenhof side
tname // teacher name
title // lesson title
students // number of students in that class
timezone // student timezone
}
```
The output is in array because there can be multiple results (like the available class API response).

## 6. Attendance data reports.
