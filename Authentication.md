# Overview

Yummers-Rest is secured with some basic authentication and has role based restrictions. The following roles are defined for the application

* ROLE_BASIC
 * has access to any GET request
* ROLE_ADMIN
 * has access to most POST requests, anything that requires administration
* ROLE_SUPER
 * has full access

# Calling applications

Wrapper applications should define at a minimum the roles for BASIC and ADMIN.