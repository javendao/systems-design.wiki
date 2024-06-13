# Single Server Setup

A Single Server Setup can be accomplished using an AWS EC2 Instance to host a Web Server and Route 53 for the DNS.

AWS is a cloud provider that you can use on-demand and scale easily.

An AWS account is needed to use the services provided by AWS. AWS offers a free-tier account for the first year that can be used to test its services. Not all the services are free in the free-tier account. The following is needed to create an AWS account:
- An email account.
- A credit card (AWS will charge $1 to verify the account is valid.
- A phone number.
- An Address

## Create an AWS Account
- Go to https://aws.amazon.com and Sign up.
- It will ask you for your email, address, credit card, and phone number.
- Choose Basic Support.

## AWS Cloud
### AWS Regions
- AWS has Regions around the world.
- A region is a cluster of data centers.
- Most AWS services are region-scoped.
- Choose a region based on compliance, proximity, available services, and pricing.
### Availability Zones
- A Region has 2 or more availability zones.
- Each availability zone has a redundant data center configuration.
### AWS Edge Locations
The Edge locations are CDNs that deliver content to users at low latency.
### Identity and Access Management (IAM)
- Global service
- Root account created by default, it should not be used or shared.
- Users can be grouped.
-- Users can belong to more than one group
-- Groups cannot contain other groups
-- Users don't have to belong to a group
-- Users or groups can be assigned policies with permissions to the resources and services
- IAM Policies
-- Apply the least privilege principle: don't give more permissions than a user needs.
-- Inline policies for individual users
-- Police Inheritance
-- IAM policies structure:
--- version: always include "2012-10-17"
--- id: identifier (optional)
--- statement: required:
---- sid: identifier for the statement (optional)
---- Effect: (Allow, Deny)
---- Principal: Account/user/role to which this policy applies
---- Action: list of actions that have the effect defined above
---- Resource: list of resources to which the actions apply
---- Condition: conditions for when this policy is in effect (optional)
- IAM Password Policy
-- Strong password: set a minimum length, require character types, allow users to change their passwords, password expiration, prevent password re-use.
- Multi-Factor Authentication - MFA
-- MFA: password you know + security device you own
-- MFA Options:
--- Virtual MFA device
--- Universal 2nd Factor: U2F key (YubiKey)
--- Hardware Key FOb
--- AWS GovCloud Surepass




