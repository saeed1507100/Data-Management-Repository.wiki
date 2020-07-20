## Introduction 

We will collect nagad data and process the data in this procedure

## Business/IT/Supplier Contact Information and contribution part in whole development. 

* Tanzidul Islam: +8801610006556
* Nusrat Momtahana: +880 1833184008
* Kayes Ahmad Khan: +8801833182235
* Harun-Or-Rosid: 01833182809

## Input details 
Source details (Example)….

*	Source name: Nagad Data
*	Source host name: 10.104.69.15
*	Transfer Mode: FTP 
*	File transfer frequency: Once in a day
*	File naming convention: request_report_ddmmyyyy.csv
*	File directory: /Nagad-live/report
*	File format: 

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

*	Process Name: Nagad Data processing 
*	Script/Program: robi_base_coversion_eod_data_load.sh
*	Script/Program written: Linux Shell (bash), Python, PL/SQL, python
*	Orchestration: Cron Job
*	Frequency: Runs every Day for Once 
*	Output: Oracle Table<DWADM.TBL_TRANS_ROBI_BASE_CONVERSION_EOD_DATA>
*	Table structure: As in the file field.

## Dataflow Diagram and Description of every component

![](https://github.com/saeed1507100/Data-Management-Repository/blob/master/nagad.PNG?raw=true)

## Quality and housekeeping information

Keep data for 6 months

## Basic troubleshooting
*	If data is not loading?
*	Check if script log for any error message 
