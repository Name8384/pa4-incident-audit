# Incident Audit

## Optional

R1 (Nagios): The Seed check was not correctly reading the seed in the JSON text. Fixed this by adding quotation marks around "seed": 26 so the program treats it as one piece of text.

R2 (Elasticsearch): The NDJSON file was missing a newline at the end. Fixed this by adding the required final newline.

## Fault 1: Uptime calculation 

Symptom: The problem was that the uptime calculation was not correctly handling a system with zero devices. 

Cause: The function only checked whether the total number of devices was less than zero instead of checking whether it was less than zero or equal to zero.

Fix: Changed the condition from total < 0 to total <= 0 so the function returns 0.0 when there are no devices in linkwatch.py.

Prevent: Test edge cases for example what happens if the number is 0 or a negative number or a decimal.

## Fault 2: Incorrect HTTP status code

Symptom: The problem with the HTTP status was showing 500 for when devices were down instead of 503. 

Cause: The status-code function was returning 500 when the summary contained down devices. 

Fix: Changed the return statement from 500 to 503 in linkwatch.py. 

Prevent: Double check that status codes match the correct error. For example, if a webpage can't be found, it returns the error code 404.

## Fault 3: Dockerfile argument declaration order

Symptom: The Docker file was not getting the right SEED value for label. 

Cause: two lines were mixed up which were ARG SEED=26 and LABEL org.bytown.seed=$SEED. The order in the Docker file was LABEL org.bytown.seed=$SEED and ARG SEED=26.

Fix: I put ARG SEED=26 above LABEL org.bytown.seed=$SEED. Fixed in Dockerfile.

Prevent: check the order of instructions in the Dockerfiles, especially when one instruction depends on another.

## Fault 4: Wrong Docker Compose image tag

Symptom: Docker was referencing an image with the wrong seed number. 

Cause: The image tag was set with the wrong seed which was 33 when mine is 26. 

Fix: changed the image name to bytown-linkwatch:seed-26 so it matches my seed and the rest of the project this was fixed in compose.yaml.

Prevent: To prevent this issue from happening again double check that you are using the right seed and that you seed value is consistent in the rest of the files. 


## Fault 5: Ansible inventory group name

Symptom: Ansible  was trying to deploy an application to a group of servers that weren't defined in the inventory. 

Cause: The playbook was using webservers as the group name, but the actual inventory group is web which contains bytown-web1-26 and bytown-web2-26.

Fix: change hosts: webservers to hosts: web so ansible edits the correct group. Fixed in ansible site.yml.

Prevent: Compare the group names in the playbooks with the inventory file before running them.

## Fault 6: Jenkins pipeline order

Symptom: Jenkinsfile was building the docker image before the test stage to see if it works.

Cause: The Build image stage was placed above the Test stage in the Jenkinsfile.

Fix: Place the Test stage above the Build image stage. Fixed in Jenkinsfile.

Prevent: Make sure to put your test stage before your build stage to see if it works because doing it the other way is too late and makes the test stage pointless.  

## Fault 7: Ansible log file location

Symptom: Ansible was not checking the correct location for the log file which means that Ansible could go into a loop of trying to start an application that actually does not exist. 

Cause: The application was saving its log file in one folder, while  Ansible was trying to look for it in a totally different folder.

Fix: change the path to {{ app_dir }}/linkwatch.out so Ansible checks the same location where the log file is actually created. Fixed in ansible: site.yml.

Prevent: To prevent this from happening make sure that the file paths match between each other to make sure it doesn't run the same task again unnecessarily.

## Fault 8: Ansible restart handler

Symptom: The problem is that the Linkwatch server might not start again properly because Ansible tries to restart it which can lead to issues. 

Cause: The pkill command  would stop the server and could also accidentally stop the command that was trying to restart the process. 

Fix: Changed server.py to [s]erver.py in the command so it only matches the server process. Also added || true so the restart can continue even if the server is not already running. Fixed ansible: site.yml

Prevent: Be more careful when using commands that stop running programs to make sure they don't accidentally stop the wrong process.