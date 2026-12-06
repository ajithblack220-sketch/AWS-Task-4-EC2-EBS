# AWS-Task-4-EC2-EBS
AWS EC2 Linux and Windows web server deployment with EBS volumes, snapshots, and snapshot restoration.

# AWS Task 4 – EC2 and EBS Implementation

## Project Overview
This project demonstrates launching Linux and Windows EC2 instances, configuring web servers, attaching EBS storage volumes, creating snapshots, and restoring new volumes from snapshots.

## Technologies Used
- Amazon EC2
- Amazon EBS
- Amazon Linux 2023
- Windows Server 2022
- Apache HTTP Server
- IIS Web Server

## Implementation Steps

### 1. Linux EC2
- Launched an Amazon Linux EC2 instance.
- Installed and configured Apache.
- Hosted a sample HTML webpage.

### 2. Windows EC2
- Launched a Windows Server EC2 instance.
- Installed and configured IIS.
- Hosted a sample HTML webpage.

### 3. EBS Configuration
- Created separate 5 GiB EBS volumes.
- Attached volumes to Linux and Windows EC2 instances.
- Initialized and verified storage.

### 4. EBS Snapshots
- Created snapshots of both EBS volumes.
- Verified snapshot completion.

### 5. Volume Restoration
- Created new EBS volumes using the respective snapshots.
- Verified the restored volume resources.

## Screenshots
Refer to the Screenshots folder for implementation evidence.

## Conclusion
Successfully implemented Linux and Windows EC2 web servers, configured EBS storage, created snapshots, and restored new volumes from snapshots.
