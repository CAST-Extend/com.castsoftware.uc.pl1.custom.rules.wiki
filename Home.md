Welcome to the com.castsoftware.uc.pl1.custom.rules wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a set of specific custom quality rules for PL/1 applications.

<a name="situation"></a>
# In what situation should you install this extension?
When your Mainframe application contains PL/1 programs, and specific naming conventions and architecture rules have been observed.     
In other cases, this extension has no purpose should not be deployed.


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.11 and 8.3.4, and will be also in future versions.
It relies on MAv2.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Perform a normal PL/1 analysis (Product extension) for the PL/1 part.

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
MAv2 will add specific properties to objects, when count of pattern > 0.

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:
MAv2 log    
DSS_HISTORY : snaspshot local computation


<a name="expect"></a>
# What results can you expect?
New quality rules will be computed and integrated in the AIP Dashboards.

<a name="rules"></a>
## List of quality rules
The list of rules is available in extension's folder **DevTools**, Excel workbook **XLS2XML_MetricTree_PL1_700_V2.8_CUSTPL1.xlsm**.    
It is reproduced here as an image for quick access.

![30 custom QRs](https://github.com/CAST-Extend/com.castsoftware.uc.pl1.custom.rules/blob/master/30_rules_3.0.x.png?raw=true)


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- properties set by MAv2 : move to SDK-based extension would be a plus

<a name="RNs"></a>
## Release Notes

## Version 3.0.11 Release Notes  
* July 2018
* Initial release, extracted from 2011 work for specific customer in Belgium        
* Developed and tested on AIP v8.3.x 
