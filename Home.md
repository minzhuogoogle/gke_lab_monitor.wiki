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

* Available log list:
mzhuo@linux-ws:~$ gcloud logging logs list
NAME
projects/csp-gke-231805/logs/%2Fvar%2Flog%2Fgoogle_init.log
projects/csp-gke-231805/logs/appengine.googleapis.com%2Frequest_log
projects/csp-gke-231805/logs/appengine.googleapis.com%2Fvm.events
projects/csp-gke-231805/logs/autoscaler
projects/csp-gke-231805/logs/cloudaudit.googleapis.com%2Factivity
projects/csp-gke-231805/logs/cloudaudit.googleapis.com%2Fdata_access
projects/csp-gke-231805/logs/cloudaudit.googleapis.com%2Fsystem_event
projects/csp-gke-231805/logs/compute.googleapis.com%2Factivity_log
projects/csp-gke-231805/logs/container-runtime
projects/csp-gke-231805/logs/container_runtime
projects/csp-gke-231805/logs/coredns
projects/csp-gke-231805/logs/dependencies
projects/csp-gke-231805/logs/deployer
projects/csp-gke-231805/logs/docker
projects/csp-gke-231805/logs/eip_puppet_logs
projects/csp-gke-231805/logs/etcd
projects/csp-gke-231805/logs/etcd-empty-dir-cleanup
projects/csp-gke-231805/logs/event-exporter
projects/csp-gke-231805/logs/events
projects/csp-gke-231805/logs/fluentd-gcp
projects/csp-gke-231805/logs/fluentd-gcp-scaler
projects/csp-gke-231805/logs/gitaly
projects/csp-gke-231805/logs/gitlab-1-postgresql
projects/csp-gke-231805/logs/glbc
projects/csp-gke-231805/logs/heapster
projects/csp-gke-231805/logs/heapster-nanny
projects/csp-gke-231805/logs/kube-apiserver
projects/csp-gke-231805/logs/kube-controller-manager
projects/csp-gke-231805/logs/kube-proxy
projects/csp-gke-231805/logs/kube-scheduler
projects/csp-gke-231805/logs/kubectl
projects/csp-gke-231805/logs/kubedns
projects/csp-gke-231805/logs/kubelet
projects/csp-gke-231805/logs/kubernetes-dashboard
projects/csp-gke-231805/logs/manager
projects/csp-gke-231805/logs/metadata-proxy
projects/csp-gke-231805/logs/metrics
projects/csp-gke-231805/logs/metrics-server
projects/csp-gke-231805/logs/metrics-server-nanny
projects/csp-gke-231805/logs/migrations
projects/csp-gke-231805/logs/minio-mc
projects/csp-gke-231805/logs/nginx-ingress-controller
projects/csp-gke-231805/logs/node-journal
projects/csp-gke-231805/logs/node-problem-detector
projects/csp-gke-231805/logs/omgwtfssl
projects/csp-gke-231805/logs/partner_activities_check
projects/csp-gke-231805/logs/prom-to-sd
projects/csp-gke-231805/logs/prometheus-to-sd
projects/csp-gke-231805/logs/prometheus-to-sd-exporter
projects/csp-gke-231805/logs/redis
projects/csp-gke-231805/logs/shared-secrets
projects/csp-gke-231805/logs/sidekiq
projects/csp-gke-231805/logs/sst_df_gce_linux_systemd
projects/csp-gke-231805/logs/stderr
projects/csp-gke-231805/logs/stdout
projects/csp-gke-231805/logs/syslog
projects/csp-gke-231805/logs/task-runner
projects/csp-gke-231805/logs/unicorn
projects/csp-gke-231805/logs/varlog%2Fsystem
mzhuo@linux-ws:~$ 
