## Queries: User Reporting

### Overall Course Completion Report for User by ID
```
/* 
    Replace {userID} with Users ID
*/

SELECT 
    u.firstname AS 'First Name',
    u.lastname AS 'Last Name',
    concat('&lt;a target="_new" href="%%WWWROOT%%/course/view.php?id=',c.id,'"&gt;',c.fullname,'&lt;/a&gt;') AS 'Course', 

IFNULL((SELECT COUNT(gg.finalgrade) 
    FROM mdl_grade_grades AS gg 
    JOIN mdl_grade_items AS gi ON gg.itemid=gi.id
    WHERE gi.courseid=c.id
     AND gg.userid=u.id
     AND gi.itemtype='mod'
     GROUP BY u.id,c.id),'0') AS 'Activities Completed',
 
IFNULL((SELECT COUNT(gi.itemname) 
    FROM mdl_grade_items AS gi 
    WHERE gi.courseid = c.id
     AND gi.itemtype='mod'), '0') AS 'Activities Assigned',
 
/*show 100% complete and date if course completion record exists. show incomplete otherwise*/
(SELECT IF(cc.timecompleted&lt;&gt;0,
(SELECT CONCAT('100% completed ', FROM_UNIXTIME(MAX(cc.timecompleted),'%m/%d/%Y'))
FROM mdl_course_completions
WHERE mdl_course_completions.course=c.id
AND mdl_course_completions.userid=u.id), 'incomplete')) AS 'Date Completed'
 
FROM mdl_course AS c 

JOIN mdl_context AS ctx ON ctx.instanceid = c.id
JOIN mdl_role_assignments AS ra ON ra.contextid = ctx.id 
JOIN mdl_user AS u ON u.id = ra.userid 
JOIN mdl_user_enrolments ue ON ue.userid=u.id
JOIN mdl_enrol e ON e.id=ue.enrolid
RIGHT JOIN mdl_course_completions cc ON cc.course=c.id and cc.userid=u.id 
JOIN mdl_role AS r ON r.id = e.roleid

WHERE  ra.roleid='5' 
AND u.id = '{userID}'  
GROUP BY u.id, c.id
ORDER BY u.lastname, u.firstname, c.fullname
```

### Count Students, Student Course Views, Average View per Student
```
/* 
    counting the amount of students, student course views (hits)
    and the average view per student, a few other peices of data
    (such as the path and a few id's) are thrown in to make it useful.
*/

SELECT
    y.TopLevelCatID,
    description AS TopLevelCatName,
    y.CategoryID,
    y.CategoryName,
    y.CategoryPath,
    y.CourseID,
    y.CourseName,
    y.Views,
    y.Students,
    y.ViewsPerStudent
FROM
    mdl_course_categories cats
    
    INNER JOIN (
        SELECT
            x.CourseID,
            x.CourseName,
            x.Views,
            count(*) AS Students,
            (x.Views/count(*)) AS ViewsPerStudent,
            TRIM(LEADING '/' FROM SUBSTRING_INDEX(x.CategoryPath, '/', 2)) AS TopLevelCatID,
            x.CategoryID,
            x.CategoryName,
            x.CategoryPath
        FROM
            mdl_role_assignments roles
        INNER JOIN (
            SELECT
                course.id AS CourseID,
                course.fullname AS CourseName,
                count(*) AS Views,
                categories.id AS CategoryID,
                categories.name AS CategoryName,
                categories.path AS CategoryPath,
                context.id AS ContextID
            FROM
                mdl_course_categories categories
            INNER JOIN mdl_course course 
                ON categories.id = course.category
            INNER JOIN mdl_log log 
                ON course.id = log.course
            INNER JOIN mdl_context context 
                ON course.id = context.instanceid
            WHERE
                log.module = "course"
            AND 
                log.action = "view"
            AND
                context.contextlevel = '50'
            GROUP BY
                categories.id,
                categories.name,
                categories.path,
                course.fullname,
                course.id
        ) x
            ON roles.contextid = x.ContextID
            WHERE
                roles.roleid = '5'
            GROUP BY
                x.CourseID,
                x.CourseName,
                x.CategoryID,
                x.CategoryName,
                x.CategoryPath,
                x.Views
    ) y ON cats.id = y.TopLevelCatID
    ORDER BY
        y.CategoryName, y.CourseName
```



### Show all courses a student is enrolled in
```
/*
    Show all courses a student is enrolled in
    Replace {userID} with Users ID
*/
SELECT
c.id as CourseID, c.fullname as CourseName, usr.firstname, usr.lastname, usr.id, usr.username, usr.email
FROM mdl_course c
INNER JOIN mdl_context cx ON c.id = cx.instanceid
AND cx.contextlevel = '50'
INNER JOIN mdl_role_assignments ra ON cx.id = ra.contextid
INNER JOIN mdl_role r ON ra.roleid = r.id
INNER JOIN mdl_user usr ON ra.userid = usr.id
WHERE r.name = 'Student' /* users Role */
AND usr.id = '{userID}' /* userID */
ORDER BY CourseName, usr.lastname
```

### Show all courses a student is enrolled in (Method 2)
```
/*
    Show all courses a student is enrolled in (Method 2)
    Replace {userID} with Users ID
 */

SELECT c.id as CourseID, c.fullname as CourseName, u.firstname, u.lastname, u.email, u.id 
FROM mdl_course c 
LEFT OUTER JOIN mdl_context cx ON c.id = cx.instanceid 
LEFT OUTER JOIN mdl_role_assignments ra ON cx.id = ra.contextid 
AND ra.roleid = '5' 
LEFT OUTER JOIN mdl_user u ON ra.userid = u.id 
WHERE cx.contextlevel = '50'
AND u.ID = '{userID}';
```

### Is User enrolled in course
``` 
/* 
    Is Usere Enrolled in Course 
    Replace {userName} with full username
        alt:  Replace {userID} with Users ID
    Replace {courseID} with the Course ID 
*/

SELECT count(*)
FROM mdl_user_enrolments a, mdl_enrol b, mdl_user c
WHERE c.username='{userName}'
/* WHERE c.id = '{userID}' */
AND a.userid=c.id
AND b.courseid={courseID}
AND a.enrolid=b.id
```