# Queries: General

### Match System Roles
```
/* 
	Match System Roles
	one of these is not like the other
*/

SELECT rc.capability, 
	GROUP_CONCAT(if(r.id=1, 'X', NULL)) as Manager,
	GROUP_CONCAT(if(r.id=5, 'X', NULL)) as Student,
	GROUP_CONCAT(if(r.id=11, 'X', NULL)) as LTReporter,
	GROUP_CONCAT(if(r.id=12, 'X', NULL)) as Employee
FROM mdl_role_capabilities rc 
LEFT JOIN mdl_role r
	ON rc.roleid=r.id
GROUP BY rc.capability;
```



## Update Queries
### Mass Replace Page Content
```
/*
	Replace 'str2replace' with search string.
	Replace 'replacewith' with updated string.
*/

UPDATE mdl_pageltu
SET content = REPLACE(content, '{str2replace}', '{replacewith}'
WHERE content LIKE '%{str2replace}%'
``` 



### Set default Quiz settings
```
UPDATE mdl_quiz 
SET preferredbehaviour = 'deferredfeedback',
	reviewattempt = '69632',
	reviewcorrectness = '4096',
	reviewspecificfeedback = '0', 
	reviewgeneralfeedback = '0', 
	reviewrightanswer = '0', 
	reviewoverallfeedback = '4368', 
	reviewmarks = '4368',
	questionsperpage = '0', 
	shufflequestions = '0', 
	shuffleanswers ='0', 
	showuserpicture = '0', 
	showblocks = '0';
``` 



### Update Hardcoded Protocol and URI
```
UPDATE mdl_pageltu
SET content = REPLACE(content, '<a href="http://univ-dev2.labtechsoftware.com/', '<a href="{DOMAIN}/')
WHERE content LIKE '%<a href="http://univ-dev2.labtechsoftware.com/%'
```

```
UPDATE mdl_certificate
SET intro = REPLACE(intro, '<a href="http://univ-dev2.labtechsoftware.com/', '<a href="{DOMAIN}/')
WHERE intro LIKE '%<a href="http://univ-dev2.labtechsoftware.com/%'
```

```
UPDATE mdl_quiz
SET intro = REPLACE(intro, '<a href="http://univ-dev2.labtechsoftware.com/', '<a href="{DOMAIN}/')
WHERE intro LIKE '%<a href="http://univ-dev2.labtechsoftware.com/%'
```



__TODO:__ Add query for quiz questions (images and junk sometimes)
