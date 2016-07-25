# Instapp Release Plan

<!-- MDTOC maxdepth:6 firsth1:2 numbering:0 flatten:1 bullets:0 updateOnSave:1 -->

[Release Plan for v0.1](#release-plan-for-v01)   
[Release Plan for v0.2](#release-plan-for-v02)   
[Release Plan for v0.3](#release-plan-for-v03)   
[Release Plan for v0.4](#release-plan-for-v04)   
[Misc Features](#misc-features)   

<!-- /MDTOC -->

## Release Plan for v0.1

| Step | Status |
|:----|:----|
| User can log in | Done |
| User can log out | Done |

## Release Plan for v0.2

| Step | Status |
|:----|:----|
| User can get a list of open tasks | Done |
| User can enable a device from open tasks | Done |
| User can disable a device from open tasks | Done |

## Release Plan for v0.3

| Step | Status |
|:----|:----|
| Instapp uses an external configuration file | Moved to next version. Code needs to be refactored. |
| Add proper error handling for when Instapp can't reach the BaasBox server | Done |

## Release Plan for v0.4

| Step | Status |
|:----|:----|
| Refactor code into proper modules | Done |
| It is possible to read a QR code in order to find a task | Done |
| Provide a plugin for SDN controller to check if a metering unit is enabled or not | Done |
| Implement Design Guide principles to Instapp GUI | Won't be done |
| Connect Instapp and BaasBox with the other sevices | Done |

## Misc Features

This is a list of possible features that could be implemented if there is enough time.

- Security considerations
  - tokens expire
  - token refresh
  - user groups and users
- Implement more detailed data to metering units
- Installer needs to input installation information on activation
- Automatic setup of required users for BaasBox on first startup
