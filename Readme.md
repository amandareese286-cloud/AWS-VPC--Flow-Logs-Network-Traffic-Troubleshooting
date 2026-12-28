# AWS VPC Flow Logs & Network Troubleshooting

## Project Overview

This project demonstrates the configuration of Amazon VPC flow logs to identify, store, and analyze network traffic within an Amazon Virtual Private Cloud(VPC). 

VPC Flow Logs provide visibility into IP traffic traveling through network interfaces, aid in identifying connectivity issues, investigate accepted and rejected traffic, and troubleshoot network configuration failures.

The collected data is stored in an Amazond S3 bucket and analyzed to understand network traffic patterns and root cause of possible connectivity failures.

## Scenario

A healthcare organization experiences intermittent connectivity issues with an applicatio hosted in AWS. This project details how the investigation of the network configuration would occur. 

To identify the source of the issue, VPC flow logs are enabled to monitor network traffic. AWS S3 bucket is created to store the data collected from the flow logs. This data is analyzed to identify accepted and rejected traffic. 

By analyzing the network traffic an engineer is able to identify possible securty group,network ACL's or routing configuration issues. These issues would contribute to connectivity failure. 

Determining the root cause of the failures leads to formulating a recovery plan and ultimately restoring connectivity. 

## Project objectives
- Create an Amazon S3 bucket to save VPC Flow Log data
- Configure VPC Flow Logs to capture all IP Traffic passing through network interfaces in the VPC
- Download and analyze VPC Flow Logs
- Investigate VPC configuration issues using etwork traffic data
- Identify rejected and accepted traffic
- Apply troubleshooting techniques to evalute network connectivity. identify root cause of failure and document solution

## AWS Services Used
Amazon VPC, Amazon EC2, Amazon S3, VPC Flow Logs, Secuiry Groups, Network ACLs, Route Tables, Internet Gateway

## Technologies & Tools
AWS CLI, Linux, Bash, grep, JSON, Linux file navigation

## Environment/Architecture
AWS Region: US-WEST-2
### Architecture Overview
1. VPC Flow Logs capture network traffic from VPC's network interface
2. Records are delivered to an AWS S3 bucket
3. Log files are downloaded to the Linux CLI- compressed files extracted
4. Linux commands used to filter and investigate records

### Traffic Analysis Focus 

- Source and destination IP addresses
- Source ad destination ports
- Network protocols
- Traffic action = Reject or Accept
- Start and End timestamps

## Implementation and Configuration

### 1. Created the S3 bucket to serve as the storage destination for VPC flow log records.


### 2. Configure VPC Flow Logs
Created Flow logs to capture all traffic associated with the VPC's network interfaces.

### 3. Download and Extract Flow log data

Navigated into the subdirectory that contained the dowloaded Flow logs files. Extracted the files from the compressed GNU ZIP files for analysis.

### 4. Analyze flow log records
- Searched the records to filter out REJECT traffic. - Narrowed those results to only port 22 SSH because that was where the connectivity issue was.
- Reviewed source and destination IP addresses
- Converted UNIX timestamps into human readable data and time format and analyzed to pinpoint whhen rejected traffic occurred

The filtered records provided visibility into rejected SSH connection attempts and helped narrow the investigation to traffic targeting port 22.

The source IP address provided information about the originating network address, while the destination IP and port identified the targeted resource and service.

## Troubleshoot & Analysis
### Issue 1: Web Server Connectivity Failure

Scenerio: EC2 hosted web server was not accessible through it's public IP address

### Investigation
1. Identified the destination public IP address 
44.255.28.32 and used nmap to scan to identify accessible network ports
2. Inspected the associated security groups- confirmed inbound access to TCP ports 80 http and 22 SSH was allowed
3. Inspected route tables associated with the subnet- found no default route to internet gatewat
4. confirmed internet gateway was created and associated to the subnet. 

Root cause: The nmap scan returned " host seems down" and was unable to confirm if the host was accessible. Upon researching, the Public subnet's route table were missing a route directing internet- bound traffic to an Internet gateway

Resolution: created a route
destination= 0.0.0.0/0
target= Internet Gateway
reloaded 44.255.28.32 using http protocl in the browser. Successful web server loaded 

## Issue 2: SSH Connectivity Failure
Scenerio: EC2 instance was experiencing SSH connectivity failures.

### Investigation
1. previous investigation of issue 1 revealed security groups allowed access on port 22 SSH and port 80 HTTP
2. Route tables were updated in previous issue
3. Used CLI to discover network ACLs associated to the subnet.
4. Identifed the rules that ALLOW or DENY port access

Root Cause: The network ACLs included a rule 40 that denied inbound traffic for port 22 SSH.

Resolution: After navigating into the network ACL the VPC rule 40 deny setting was updated to Allow.An alternative resolution could have been creating a new rule with higher priority. Network ACLs evaluate rules from lowest number to highest. Making a new rule 30 allow 22 would have worked as well. Retested the SSH instance connection and it loaded successfully. 

7. Results

Successfully completed the following tasks:

- Created an S3 bucket for VPC Flow Log storage.
- Enabled VPC Flow Logs to capture all traffic.
- Verified log delivery to Amazon S3.
- Downloaded and extracted compressed flow log files.
- Used grep to filter rejected network traffic.
- Isolated rejected SSH traffic targeting destination port 22.
- Converted Unix timestamps into human-readable date and time formats.
- Identified and corrected a missing Internet Gateway route.
- Identified and corrected a Network ACL rule denying inbound SSH traffic.
- Successfully verified web server access over HTTP.
- Successfully verified SSH connectivity after modifying the NACL.

## Key Takeaways

This lab provided hands-on experience with AWS network monitoring, Linux log analysis, and network troubleshooting. This project strengthened my understanding of AWS networking and demonstrated how network monitoring and configuration analysis can be used to investigate and resolve connectivity issues.

## Key concepts reinforced:

VPC Flow Logs| Security Groups|Network ACLs| Route Tables| Internet Gateways| Linux Log Analysis| Troubleshooting Methodology

## Screenshots

The following screenshots provide visual evidence of the AWS S3 bucket and Flow Logs configuration, network traffic analysis, troubleshooting steps, and connectivity verifications. The investigation process, root cause, and the solutions implemented are detailed below.

### 1. AWS S3 Bucket Configuration

![S3 bucket](Screenshots/create-s3-bucket.png)

Created an AWS S3 Bucket to store VPC Flow Logs for network analysis.

### 2. VPC Flow Logs Configuration

![Flow Logs](Screenshots/create-flow-log.png)

VPC Flow Logs created to capture network traffic within the VPC. Used describe-VPC to get the VPC ID needed to create the flow logs.

![Confirm Delivery](Screenshots/confirm-flow-log.png)

Verified that the flow logs were successfully delivered to the S3 bucket.

### 3. Troubleshoot Connectivity to Web server

Checked the Security groups of the EC2 instance to confirm access allowed for 22 SSH and 80 HTTP

![Web Server Fail](Screenshots/unsuccesfulwebserver.png)

![Security Group Check](Screenshots/security-groups.png)

![22 SG](Screenshots/SG22.png)

![80 SG](Screenshots/SG80.png)

![nmap](Screenshots/nmapPing.png)
 
 Used the nmap command to investigate EC2 host reachability and identify potential network filtering

### 4. Route Tables

The security group configuration was not causing the connectivity failure. The investigation continued to the Route tables. Inspected the Public Subnet's route table and identified the missing default route to the gateway. Added the internet gateway route.

![ Public RT ](Screenshots/RT1.png)

![Default Local RT](Screenshots/RT.png)

![Gateway route added](Screenshots/RTFIXED.png)

### 5. Succesful Web Server Connectivity
![Web page success](Screenshots/WEBSERVERCHECK.png)

After adding the internet gateway route to the Public subnet the web server IP was reloaded. Connection was successful.

### 6. SSH Terminal Troubleshoot

![SSH Fail](Screenshots/SSHFail.png)

A connection to the SSH terminal for an instance was attempted but failed to connect.

### 7. Network ACLs investigation

![Describe NACL](Screenshots/ACL1.png)

![Rules](Screenshots/40DENY.png)

The NACL rules showed that rule 40 was denying inbound traffic to port 22. These became the root cause for the connectivity failure.

![Inbound Rule](Screenshots/VPCACL.png)

![Inbound Rule Updated](Screenshots/VPCACLCH.png)

After navigating into the network ACL of the VPC the inbound rules were confirmed. The deny setting was switched to allow for 22 SSH

### 8. SSH Connectivity restored

![SSH Restored](Screenshots/SSHCHECK.png)

Connection was restored after updating the inbound rule number 40 to allow 22 SSH access. 

### 9. File Extraction

![FL](Screenshots/DWNFL.png)

![download FL](Screenshots/DWNLOAD-FL.png)

Downloaded and extracted compressed flow log files for analysis

![IGW](Screenshots/Create&AttachIGW.png)

### 10. Investigate flow logs for SSH and REJECT

![Filter Flow Logs](Screenshots/DATEREJECT.png)

Filtered through the files using the grep command to isolate SSH rejected traffic. Picked a file ID to convert the timestamp from UNIX to a human readable format. 


