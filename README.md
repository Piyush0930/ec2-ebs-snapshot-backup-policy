# EC2 EBS Snapshot Backup Policy (AWS DLM)

## Overview
This repository documents the AWS Data Lifecycle Manager (DLM) policy used to automatically create EBS snapshots for an EC2 instance volume.

---

## Instance Details
- Instance ID: i-0c7fe067e904447fa
- Region: eu-west-2 (London)
- Instance Type: t3.micro
- OS: Ubuntu 24.04 LTS

---

## Backup Policy Details

### Policy Type
- EBS Snapshot Policy (AWS DLM)

### Schedule
- Frequency: Every 1 hour
- Start Time: 06:58 UTC

### Retention
- Maximum snapshots retained: 7
- Snapshot age limit: ≤ 7 hours

---

## Target Selection
The policy targets EBS volumes with the following tag:

- Key: Backup  
- Value: Yes  

---

## What This Policy Does

When triggered, AWS DLM automatically:

1. Identifies EBS volumes with matching tags
2. Creates a snapshot of each matched volume
3. Stores snapshots in the same AWS region
4. Deletes older snapshots based on retention policy

---

## Important Notes

- Snapshots are incremental (only changed blocks are saved)
- First snapshot may take longer than subsequent ones
- Snapshots are not full copies every time (cost optimized)
- No instance configuration is included (only disk data)

---

## Restore Process

To restore data from snapshot:

1. Go to AWS EC2 Console
2. Open Snapshots section
3. Select required snapshot
4. Click "Create Volume"
5. Attach volume to EC2 instance

---

## Purpose

This setup ensures:
- Frequent data backups (hourly)
- Point-in-time recovery of EBS volumes
- Protection against accidental data loss
- Cost-efficient incremental backups
