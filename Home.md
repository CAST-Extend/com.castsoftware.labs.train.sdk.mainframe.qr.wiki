Welcome to the com.castsoftware.labs.train.sdk.mainframe.qr wiki!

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
This extension provides a set of simple quality rules, aimed to quick-start new comers to the development of custom COBOL rules.


<a name="situation"></a>
# In what situation should you install this extension?    
* When your want to train yourself for Mainframe SDK, useful for designing and developing COBOL custom quality rules.   
  

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

Releases 1.0.0 is compatible with **all AIP versions from 8.3.26** and above.   (Dependency : `CAST AIP (>= 8.3.26)` ) 
It requires Mainframe Analyzer extension v1.0.0-funcrel or above. (Dependency : `Mainframe Analyzer (>= 1.0.0-funcrel)` )

<a name="SupportedDBMS"></a>
# Supported DBMS servers

CSS only.   


<a name="Configuration"></a>
# Configuration instructions

no configuration required   

<a name="Operation"></a>
# Operation instructions

**Manage** the extension (ServMan) or **INCLUDE** the extension (AIP Console)     

The extension to download from **Download Manager** is the following:    
TBD

The extension to manage in **Server Manager** is the following:    
TBD  

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

This extension is for any Mainframe applications with COBOL source code.  

<a name="Analysis"></a>
## Analysis processing

Normal process 


<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the log described below:     
**Mainframe Analyzer's log**     

   


# Sample of abnormal execution

A Traceback will be dumped in the Mainframe Analyzer's log:


<a name="expect"></a>
# What results can you expect?

A new custom quality rule available in Dashboard or with REST API.       
Only purpose : read the python module to understand the code and try to replicate the code and configuration to design your own custom rule.


<a name="rules"></a>
## List of quality rules
The following rules are computed by this extension:   

| metric_id   | rule name                                                         | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2671000     | Avoid redefining paragraph                                                                    |
| 2671002     | Avoid occurs dependending on non binary data                                                  |
| 2671004     | Section should be terminated by an empty paragraph                                            |


<a name="KnownIssues"></a>
# Known issues

- None

<a name="Limitations"></a>
# Limitations and potential enhancements

- purpose is training only   
- limited coverage in term of rules    


<a name="RNs"></a>
## Release Notes

## Version 1.0.1 Release Notes
* First public release, based on provided samples from SDK github repo   

## Version 1.1.0 Release Notes
* Small fix

