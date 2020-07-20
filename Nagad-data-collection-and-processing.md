# HANDOVER DOCUMENT

## Introduction 

We will collect nagad data and process the data in this procedure

## Business/IT/Supplier Contact Information and contribution part in whole development. 

Tanzidul Islam: +8801610006556
Nusrat Momtahana: +880 1833184008
Kayes Ahmad Khan: +8801833182235
Harun-Or-Rosid: 01833182809

## Input details 
Source details (Example)….
a.	Source name: Nagad Data
b.	Source host name: 10.104.69.15
c.	Transfer Mode: FTP 
d.	File transfer frequency: Once in a day
e.	File naming convention: request_report_ddmmyyyy.csv
f.	File directory: /Nagad-live/report
g.	File format: 

## Data Description
|Column|Data Type|Data Meaning|
|--|--|--| 
|ID | (Integer) | Unique identifier for each transaction|
|Timestamp | (Date) | Transaction Timestamp (format : dd/MM/yyyy hh:MM:ss)|


|Mobile Number | (String) | Customer msisdn /User Account |
|Channel| (String) | Events (APP - NID_INFO_APP, USSD- NID_INFO_USSD)|
|Reference_Info/ Session Id | (String) | Unique reference no/ session id for each transaction depending on APP(reference no) or USSD(session id)|
|Status Code | (String) | Transaction status code (success/failure codes as provided by the reddot middleware service);001 for success, 000 for in progress, others for failure.|
|Status | (String) | Status Details|





## Process details

This section details out the processing script/program

a.	Process Name: Nagad Data processing 
b.	Script/Program: robi_base_coversion_eod_data_load.sh
c.	Script/Program written: Linux Shell (bash), Python, PL/SQL, python
d.	Orchestration: Cron Job
e.	Frequency: Runs every Day for Once 
f.	Output: Oracle Table<DWADM.TBL_TRANS_ROBI_BASE_CONVERSION_EOD_DATA>
g.	Table structure: As in the file field.


