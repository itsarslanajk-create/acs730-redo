# Lab 1

In the Lab1 I created the course work template repository and made it public.
Then I created a course long ec2 workstation with amazon linux with attached instance profile as LabRole.
And only allowed security group ingress rule for SSH from MY IP to connect to the workstaiton.
After I SSH into my workstation i checked the aws sts get-caller-identity to find verify the authentication from 
labrole.

I installed git and github on the workstaiotn and then cloned the repo on my local.

In the first step on my workstation on my local repostiroty folder  I created a .gitignore file, then staged the 
change for committing and then committed the change with a message. 
Then i pushed the repo to the origin main so that my remote repo is updated.

In next step i created four AWS CLI wrapper files, each of these files does is to 
1. Create a security group, gets my IP from curl -s https://checkip.amazonaws.com, creates a security group, assign 
a security group name and description and adds the security group id as a GROUP ID variable. And then i added ingress
rule for SSH on port 22 for TCP traffic from my IP instead of allowing from everywhere..
2. Creates a EC2 instance script which defines and AMI ID and then creates and Instance using the AMI ID and records
the instance ID from querying the JSON output as a text and then echo instance launchede with instane ID
3. Delete EC2 instance
4. Delete the security group

Made all these 4 files executable by changing the permission use chmod +x and then executed one by one, first the
security group, then the instance and after verifying everything created on AWS console, executed the delete scripts
that teared down the created resources.

Then staged the changes, committed to main and then pushed to origin.

Next step I also learned checkout to a new branch with git checkout -b. In the new branch I created this README.md 
file in the lab1 folder, and then I am going to commit the changes to the new branch, and pushed ot origin.
After that i have two branches now, one is main and the new one is named "adding-readme-lab1" then on Github i created a 
pull request and then merged pull request and then synced the change on my workstation by checking out back to main
using git checkout and then git pull.
