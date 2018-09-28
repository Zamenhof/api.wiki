### Summary
1. Available class
2. Book class

## 1. Available class
**URL:** https://laplive.me/api/available-class_v2.php (staging server only).  

**Input parameters:**
* Key (school identifier. - mandatory)
* contentid_type (external or Zamenhof. The value can be: <none> or "ext". - optional)
* courseid (course id for the lesson. - mandatory)
* moduleid (course id for the lesson. - mandatory)
* studentid **¹** (student identifier. - optional)
* studentid_type **¹** (external or Zamenhof. The value can be: <none> or "ext". - optional)
* start (start date time. - mandatory)
* count (number of classes to show. - mandatory)

**¹** For earlier version, this student id defined time zone (either according to student time or school administrator account time). For v2, all time zones are according to [GMT](https://time.is/GMT) so these 2 parameters are not required anymore.

**Output parameters:**
* List of booked classes with classid, date and time , teacher and lesson information.
* List of available slots with the available teachers for next 48 hours. In this list there is a new value named bookid
* This bookid is required to be used inplace of classid when a booking will be proceed with the available vacant slot (instead of a booked group class). 

## 2. Book class.
**URL:** https://laplive.me/api/book-class_v2.php (staging server only). 

**Input parameters:**
* key (school identifier. - mandatory)
* studentid (student identifier - mandatory)
* studentid_type (external or Zamenhof. The value can be: <none> or "ext". - optional)
* classid (available from api V2. It is required to book a particular group class. - mandatory)
* bookid (in case of a vacant slot, this will be required. - mandatory)
* duration (required for vacant slot booking with bookid, integer, if not passed then default will be 25 minutes). 
  
**Note:**  
Either _classid_ for booked group classes or _bookid_ for available slots booking need to be used.

**Output parameters:**  
If successful = the registered package data.  