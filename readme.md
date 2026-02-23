- Log into ASW, AMI user preferably, Root User if necessary.
- Go to Security Groups on side menu
- Create security group
  - For Inbound rules; add rule, make your rule type http, and your source Anywhere-ipv4
  - Make sure to not touch Outbound rules
    
*Add tags if you'd like (for organizational purposes)*
- Go to EC2
- Click on Instances, this should bring up Launch an instance
   - Name it whatever you want
- Go to Key Pair, create new Key Pair, and rename it the name of your instance. (or whatever you want)
- Go to Network Settings, select existing security group you are using, make sure it is the security group by checking last 4 characters to confirm.
- Next skip down to Advance Details, then User Data section, copy EC2 script and paste into the User Data section. 
- Launch your instance using orange button labeled "Launch instance"
- Once successfully launched, click on link in green bar. Go to Public DNS and COPY and paste link to address bar
- Make sure to type http:// before your link
   - for example: http://ec2-18-191-216-220.us-east-2.compute.amazonaws.com.
 
  
*If it does not work, make sure you have the correct security group selected. If adding inbound rules when creating new security group, be sure to selected HTTP for TYPE, Anywhere IPV4 for Source, and Website for descriptions (optional, but description is helpful for organization)*

To get rid of an instance, click on the Instances section under EC2, check the instance you'd like to get rid of, and under Instance state click "Terminate (delete) instance"# Wk1Homework9_92025
