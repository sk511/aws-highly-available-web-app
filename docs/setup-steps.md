# Implementation Steps

## 1. VPC Creation
- Created VPC with CIDR 10.0.0.0/16

## 2. Subnet Setup
- Created 2 public and 2 private subnets across 2 different AZs

## 3. Internet Gateway
- Attached IGW to VPC

## 4. Route Tables
- Public subnet → IGW
- Private subnet → NAT Gateway

## 5. NAT Gateway
- Created NAT in public subnet

## 6. EC2 Instances
- Launched EC2 in private subnet
- Installed Apache web server

## 7. Security Configuration
- Configured Security Groups and NACLs