# Active Directory Configuration

## Domain Setup

Configured a Windows Server 2022 machine as an Active Directory Domain Controller.

* Domain Name: `purplelab.local`
* Server: Windows Server 2022
* Environment: VirtualBox

## User Account Creation

Created the following domain accounts:

* `john.doe`
* `jiya`
* `svc_sql`

## Service Account Configuration

Configured a service account named `svc_sql`.

* Configured the account as a service account.
* Set the password to never expire.
* Configured the Service Principal Name (SPN):

`MSSQLSvc/sql.purplelab.local`

## Security Concepts Explored

* Active Directory user management
* Service Principal Names (SPNs)
* Service account security
* Kerberos authentication
* Potential Active Directory attack paths

## Screenshots

Refer to the Screenshots folder for visual evidence of the Active Directory and SPN configurations.
