As part of CI/CD pipeline, deploy the latest image ( latest code package version) to the docker swarm

## Playbook
We will use a dynamic version (or tag) on the image to be deployed
This version will be provided by Jenkins. The placeholder in the yaml is {{ver}}

```` sh
- hosts: qa
  become:yes
  tasks:
   - name: desc of service
     shell: docker service create --name jsrvc2 -p 2022:8080 mcowiti/sample3:{{ver}}  
````

## Jenkins job
### A. Create a deploy job
Create (dummy for now) deploy to qa job, save

## B. Package Job
We will use parameterized job on the source job

Select the package job, select **configure**, go to **Post Build** step

Select “**Trigger parameterized build on other projects**” 

Enter the name of the job you need to pass a parameter to, e.g. deploy_qa 

Under Add Parameters, select “Predefined Parameters”

Enter: bno=$BUILD_NUMBER

Save.

What this means is:  when Jenkins builds the package job, the Jenkin’s parameter named BUILD_NUMBER ($ for placeholder) will be set to bno. So after the job completes, there will be a variable called bno that has the last build number

### C. Update Deploy job
Go back to deploy job

General-> Select **this job is parameterized**, select **Add Parameter**, select **String Parameter**, add value= bno

Go to Build step. select Invoke ansible playbook, and fill the qa steps

Go to Advanced, Extra variables, Enter key= ver, value = $bno

What we are saying here is the variable ver, defined as {{ver}} in the ansible playbook, will be substituted with the placeholder $bno

Save, done

Test run
Run the package project, it should (1) package app, (2) create image, push to docker hub, (3)deploy the latest on docker swarm

Possible problems
Miss the $ in value: bno for key: ver 

For static container name, an existing service