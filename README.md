# AWS Security Monitoring & Threat Detection

## Project Overview

This project focuses on designing and implementing an AWS cloud security monitoring environment using native AWS security services.

The objective is to establish visibility into AWS account activity, identify suspicious behavior, investigate security findings, and implement automated security alerting.

This project is being developed as a hands-on exploration of cloud security operations and AWS security architecture.

## Project Objectives

- Establish centralized logging and visibility into AWS account activity.
- Implement cloud threat detection and security monitoring.
- Identify and investigate suspicious activity.
- Configure automated security alerts and notifications.
- Explore AWS-native incident detection and response capabilities.

## Technologies & Services

| Service | Purpose |
|---|---|
| AWS CloudTrail | Account activity logging |
| Amazon GuardDuty | Threat detection |
| AWS Security Hub | Centralized security findings |
| Amazon EventBridge | Event-driven alerting |
| Amazon SNS | Security notifications |
| Amazon CloudWatch | Monitoring and logging |

## Planned Architecture

The environment will integrate AWS security services to collect account activity, analyze potential threats, centralize security findings, and generate notifications.

An architecture diagram will be added as implementation progresses.

## Implementation Roadmap

- [ ] Establish a secure AWS lab environment.
- [ ] Configure AWS CloudTrail.
- [ ] Enable Amazon GuardDuty.
- [ ] Configure AWS Security Hub.
- [ ] Create EventBridge rules for security findings.
- [ ] Configure SNS notifications.
- [ ] Generate and investigate test security findings.
- [ ] Document detection and response procedures.

## Security Considerations

- Enforce least-privilege IAM permissions.
- Secure the AWS root account with MFA.
- Avoid storing credentials or sensitive information in the repository.
- Monitor resource usage and associated AWS costs.
- Document security configurations and design decisions.

## Project Documentation

Architecture diagrams, configuration details, testing results, and implementation notes will be documented here as the project develops.

## Project Status

**Status:** Planning & Initial Development

This repository will be updated throughout implementation as new capabilities are configured, tested, and documented.
