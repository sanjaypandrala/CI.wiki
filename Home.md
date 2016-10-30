#!/bin/bash -v
# change into your jenkins home.
cd /usr/share/tomcat6/.jenkins

# add any new conf files, jobs, users, and content
git add -f *.xml jobs/*/config.xml .gitignore

# ignore things we don't care about
cat > .gitignore <<EOF
log
*.log
*.tmp
*.old
*.bak
*.jar
.*
plugins/
updates/
jobs/*/builds
jobs/*/last*
jobs/*/next*
jobs/*/*.csv
jobs/*/*.txt
jobs/*/*.log
jobs/*/workspace
EOF

###### remove anything from git that no loner exists in jenkins
# git status --porcelain | grep '^ D | awk '{print $2:} xargs -r git rm

##### and finally commit and push
# git commit -m 'Automated commit of jenkins configuration ' -a
git push

