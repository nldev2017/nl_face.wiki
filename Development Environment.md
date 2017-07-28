# Development Environment

![Development Environment](icons8-Workstation-96.png)

The development environment including machine, ssh and ftp

## History

| Editor      | Modified At | Comments                            |
| ----------- | ----------- | ----------------------------------- |
| baikangwang | 7/13/2017   | Initial                             |
| baikangwang | 7/28/2017   | Added Remote Desktop Access section |

## Machine

| Name | IP            | OS        | Core                   |
| ---- | ------------- | --------- | ---------------------- |
|      | 192.168.99.33 | Fedora 25 | 4.11.8-200.fc25.x86_64 |

> Note: Select the core '4.11.8-200.fc25.x86_64' from the list of cores when restart

## Users

| Name    | Password | Role  |
| ------- | -------- | ----- |
| penny   |          | Admin |
| baikang | 5tgbNHY^ | Admin |
| tianjin | 5tgbNHY^ | Admin |

## SSH

| IP            | Port        | Auth.    |
| ------------- | ----------- | -------- |
| 192.168.99.33 | default(22) | password |

## FTP

| IP            | Port        | Auth.    | Root      | W/R   |
| ------------- | ----------- | -------- | --------- | ----- |
| 192.168.99.33 | default(21) | password | user root | write |

## Remote Desktop Access

| Host          | Port | Desktop | Password      |
| ------------- | ---- | ------- | ------------- |
| 192.168.99.33 | 10   | penny   | Same as Login |
| 192.168.99.33 | 15   | tianjin | Same as Login |
| 192.168.99.33 | 5    | baikang | Same as Login |

> __Note__: this service must be launched manually when restarting, see [TigerVNC Manual](TigerVNC-Manual.md) for details.