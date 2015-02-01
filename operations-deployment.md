## OUT DATED
This document is outdated, to be updated along with next deployment.

### Update Partner Portal Announcements
To update the "Recent Portal Updates" section of the Partner Portal, all you have to do is add a row to this spreadsheet:
<a href="https://docs.google.com/spreadsheet/ccc?key=0AkUKIsZgsqL7dE1aQzVtdTRnVmV6TkpIZXVjSk1DRmc&usp=drive_web#gid=0">https://docs.google.com/spreadsheet/ccc?key=0AkUKIsZgsqL7dE1aQzVtdTRnVmV6TkpIZXVjSk1DRmc&usp=drive_web#gid=0</a>
The entry won't show until the published column is set to 1. If it’s set to anything else, it won’t show.
Entries are not sorted so you will need to add new entries to row 2 every time. (Select row 3 and click "Insert 1 above")
__Make sure you do not modify column names or ordering!!!__


##1. Enable Moodle Maintenance Mode
An administrator can put the site into maintenance mode in _Administration > Site administration > Server > Maintenance mode_.
When a site is in maintenance mode, the link "In Maintenance Mode" is displayed near the top right of each page (except the front page) for admins.

##2. Update Infrastructure Status
Create a ticket on the LT-INF-System Status board, the type and service item drop down controls the outage type.
Put a description in summary and internal analysis then save and close the ticket when done

##3. Backup Installation

    $ ssh web@university-dev.labtechsoftware.com
    cd site
    mkdir /home/web/site/tmp
    cp -a public /home/web/site/tmp
    cp -a moodledata /home/web/site/tmp

    # backup database
    # ie: for dev
    mysqldump -uUSERNAME -pPASSWORD -hlocalhost ltuniversity > /home/web/site/tmp/ltuniversity.sql

    tar czf corebackup.LATEST.tar.gz /home/web/site/tmp


##4. Remove Old Installation

    rm -rf /home/web/site/public/*



##5. Deploy New Installation
Clone deployment script and move into /home/web/site/  (below your public htdocs).


    git clone git@bitbucket.org:labtechjason/moodle_deployment.git /home/web/site/tmp/deployment_script
    cp /home/web/site/tmp/deployment_script/{university.sh,university-dependencies.xml} /home/web/site/

    # cd /home/web/site
    bash university.sh

    #choose "/home/web/site/deploy/" as folder to deploy into, then after the deploy script finishes, copy it into your public folder.

    cp -a /home/web/site/deploy/* /home/web/site/public/
    rm -rf /home/web/site/deploy

    #copy over needed files from the previous university
    cp -a /home/web/site/tmp/public/api /home/web/site/public
    cp -a /home/web/site/tmp/public/ltu_resources /home/web/site/public
    cp -a /home/web/site/tmp/public/ltu_course_files /home/web/site/public
    cp -a /home/web/site/tmp/public/ltu_tmp /home/web/site/public
    cp -a /home/web/site/tmp/public/config.php /home/web/site/public

    #DEV cp -a /home/web/site/tmp/public/ltudocs /home/web/site/public


##6. Install
Install the site.  Keep clicking "Go, yes, submit, accept, etc etc". Don't change anything.
verify install is ok

##7. Take out of maintenance mode
Take out of maintenance mode

##8. Update Infrastructure Status
_** UPDATE PROCESS FOR REMOVING...  CLOSE TICKET?? _

##9. Cleanup
    rm -rf /home/web/site/tmp
    rm -f /home/web/site/{university.sh,university-dependencies.xml}
