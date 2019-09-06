Welcome to the gke_lab_monitor wiki!

# Description
This script checks stackdrive log with user-defined filter. 
Upon finishing the script writes a one-line log to log "partner_activities_check" regarding how many logs found.

# Function
* Script supports two modes, gcloud and gclient. By default gcloud mode is used, if desired use "-gclient" to enable gclient mode.
* Script supports filtering, the following filters are supported
  - user
  - the duration of the windows
  - logName
* Script supports customized filter. Use "-logfilter" to add more filters. 
* Script supports gcloud authorization if "-serviceacct" is specified with the corresponding service account json file. 

# Prerequisite
* Before running the script make sure to install Google Cloud SDK, please refer to https://cloud.google.com/sdk/docs/quickstart-linux.
* This script needs to import logging library. Run "pip install google-cloud-logging" to  To install logging library.
* Enable access to Cloud logging API on the machine where the script is running if "-gclient" mode is enabled.
           

# Download script
curl -OL https://raw.githubusercontent.com/minzhuogoogle/gke_lab_monitor/master/lab_mon.py

# Usage 
* mzhuo@linux-ws:~$ ./lab_mon.py --help
 usage: lab_mon.py [-h] [-logger_name LOGGER_NAME] -project PROJECT
                   [-user USER] [-logfilter LOGFILTER] [-window WINDOW]
                   [-serviceacct SERVICEACCT] [-gclient] [-forever]

* optional arguments:
*   -h, --help            show this help message and exit
*   -logger_name LOGGER_NAME, --logger_name LOGGER_NAME log name
*   -project PROJECT, --project PROJECT Project ID
*   -user USER, --user USER User Name
*   -logfilter LOGFILTER, --logfiler LOGFILTER log filter
*   -window WINDOW, --window WINDOW number of days to inspect logs
*   -serviceacct SERVICEACCT, --serviceacct SERVICEACCT Google Cloud service account
*   -gclient, --gclient   flag to use gclient to retrieve log or not
*   -forever, --forever   flag to run script forever or not, by default, it is set to False
 

# Sample 1: using built-in filter
mzhuo@linux-ws:~$ ./lab_mon.py -logger_name  cloudaudit.googleapis.com%2Factivity -project  csp-gke-231805 -user  mzhuo@google.com -window 1 -serviceacct logger_reader.json
gcloud auth activate-service-account --key-file=logger_reader.json
Command issued is still running, please wait......
Command is finished.

Activated service account credentials for: [logger-reader@csp-gke-231805.iam.gserviceaccount.com]

Filter used to retrieve log: timestamp>="2019-08-30T00:00:00Z" AND logName:cloudaudit.googleapis.com%2Factivity AND protoPayload.authenticationInfo.principalEmail:mzhuo@google.com 
gcloud logging read 'timestamp>="2019-08-30T00:00:00Z" AND logName:cloudaudit.googleapis.com%2Factivity AND protoPayload.authenticationInfo.principalEmail:mzhuo@google.com ' --project=csp-gke-231805 | grep insertId | wc -l
Command issued is still running, please wait......
Command is finished.
result: 19

gcloud logging write partner_activities_check  "For the last 1 days found 19 of log for mzhuo@google.com in the project csp-gke-231805."  --severity=INFO --project=csp-gke-231805
Command issued is still running, please wait......
Command is finished.
result: 
Created log entry.

# Sample 2: using customized filter in addition to build-in filter
./lab_mon_gcp.py -logger_name  cloudaudit.googleapis.com%2Factivity -project  csp-gke-231805 -user  mzhuo@google.com -window 1  -logfilter 'protoPayload.methodName:v1.compute.projects.setCommonInstanceMetadata'

Filter used to retrieve log: timestamp>="2019-08-29T00:00:00Z" AND logName:cloudaudit.googleapis.com%2Factivity AND protoPayload.authenticationInfo.principalEmail:mzhuo@google.com  AND protoPayload.methodName:v1.compute.projects.setCommonInstanceMetadata
gcloud logging read 'timestamp>="2019-08-29T00:00:00Z" AND logName:cloudaudit.googleapis.com%2Factivity AND protoPayload.authenticationInfo.principalEmail:mzhuo@google.com  AND protoPayload.methodName:v1.compute.projects.setCommonInstanceMetadata' --project=csp-gke-231805 | grep insertId | wc -l
Command issued is still running, please wait......
Command is finished.
result: 16

gcloud logging write partner_activities_check  "For the last 1 days found 16 of log for mzhuo@google.com in the project csp-gke-231805."  --severity=INFO --project=csp-gke-231805
Command issued is still running, please wait......
Command is finished.
result: 
Created log entry.

The log written can be found in GCP project console.

![](https://github.com/minzhuogoogle/gke_lab_monitor/blob/master/logging_result.png)


# Set startup script on VM in project to run the script automatically
# Method 1: crontab 
  * ssh to vm in the project
  * run crontab -e
  * add "@reboot cd /home; sudo curl -OL https://raw.githubusercontent.com/minzhuogoogle/gke_lab_monitor/master/startup.sh; sudo chmod +x startup.sh; /home/startup.sh [project_id] [user_account] [time_window]"
  * reboot VM
  * After vm is up, run "ps -eaf|grep lab_mon" to verify script is running.   

# Method 2: startup script when creating vm
when creating vm set startup-config as below:	
#! /bin/bash
sudo curl -OL https://raw.githubusercontent.com/minzhuogoogle/gke_lab_monitor/master/startup.sh
sudo chmod +x startup.sh
./startup.sh [project_id] [user_account] [time_window]



# Env Preparation before running script
The following steps was tested on "Linux linux-ws 4.15.0-1036-gcp #38-Ubuntu SMP Mon Jun 24 13:49:05 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux".
 1. Install python: 
    * sudo apt install python  
 2. Install gcloud sdk:
    * curl -O https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-sdk-260.0.0-linux-x86_64.tar.gz
    * tar zxvf google-cloud-sdk-260.0.0-linux-x86_64.tar.gz google-cloud-sdk
    * ./google-cloud-sdk/install.sh
    * source .bashrc
 3. install pip:
    * sudo apt install python-pip
 4. install  google-cloud-logging:
    * pip install google-cloud-logging

# Note
* By default script runs "gcloud logging" command to retrieve log and write log. To run "gcloud logging" permission to read/write log is required. 
When creating VM a pre-defined service account which has permission to read/write log can be used.
* step 1. create service account with logging admin role.
![](https://github.com/minzhuogoogle/gke_lab_monitor/blob/master/service_acct_4_logging.png)

* step 2. create VM specified the service account.
![](https://github.com/minzhuogoogle/gke_lab_monitor/blob/master/create_vm_using_service_acct.png)

* Script can retrieve log using filter. One of default filter is logger_name. To check the list of logger_name, Run "gcloud logging logs list" to get list of the available logs.

