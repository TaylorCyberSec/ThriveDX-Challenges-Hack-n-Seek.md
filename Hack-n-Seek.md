# Hack n' Seek Challenge

## Objective
Identify a critical vulnerability affecting an outdated WordPress installation.

## Reconnaissance
The website footer revealed the WordPress version:

WordPress Core 4.6

## Vulnerability Research
Researching known vulnerabilities affecting WordPress 4.6 revealed:

CVE-2016-10033 – Remote Code Execution

The vulnerability originates from the PHPMailer library used by WordPress to send emails.

## Root Cause
Improper input validation in the PHPMailer library allows command injection through email parameters.

## Impact
An attacker could exploit this vulnerability to execute arbitrary commands on the web server.

## Vulnerable Code Location
/wp-includes/pluggable.php

## Flag
08f60ae5cf4500ccc86a0601c34855ce

## Skills Demonstrated
- Web application reconnaissance
- CMS version enumeration
- Vulnerability research
- CVE analysis
