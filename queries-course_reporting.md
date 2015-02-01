# Queries: Course Reporting

### Most Active Courses
```
/* Most Active Courses */
SELECT COUNT(l.id) hits, l.course courseId, c.fullname coursename
FROM mdl_log l INNER JOIN mdl_course c ON l.course = c.id
GROUP BY courseId
ORDER BY hits DESC
```

### Sum of all Activities and Resources by Course
```
/* Sum of all Activities and Resources by Course */
SELECT m.id, m.`shortname` , m.fullname, cCount.totalcount
FROM mdl_course m
LEFT JOIN (

SELECT courseCount.course, sum( courseCount.subcount ) AS totalcount
FROM (
 
SELECT course, count( * ) AS subcount
  FROM mdl_resource
    GROUP BY course

UNION ALL SELECT course, count( * ) AS subcount
  FROM mdl_quiz
    GROUP BY course

UNION ALL SELECT course, count( * ) AS subcount
  FROM mdl_pageltu
    GROUP BY course
    
UNION ALL SELECT course, count( * ) AS subcount
  FROM mdl_certificate
    GROUP BY course

/*
UNION ALL SELECT course, count( * ) AS subcount
  FROM mdl_assignment
    GROUP BY course
UNION ALL SELECT course, count( * ) AS subcount
  FROM mdl_survey
    GROUP BY course
UNION ALL SELECT course, count( * ) AS subcount
  FROM mdl_label
    GROUP BY course
UNION ALL SELECT course, count( * ) AS subcount
  FROM mdl_glossary
    GROUP BY course
UNION ALL SELECT course, count( * ) AS subcount
  FROM mdl_wiki
    GROUP BY course
*/

) AS courseCount
GROUP BY courseCount.course
) AS cCount ON cCount.course = m.id
ORDER BY totalcount
```


### Sum of all Enrolled Students by Course
```
/* Sum of all Enrolled Students by Course */
SELECT cr.shortname, cr.fullname, count( ra.id ) AS enrolled
FROM `mdl_course` cr
JOIN `mdl_context` ct ON ( ct.instanceid = cr.id )
LEFT JOIN `mdl_role_assignments` ra ON ( ra.contextid = ct.id )
WHERE ct.contextlevel =50
GROUP BY cr.shortname, cr.fullname
ORDER BY `enrolled` ASC
```