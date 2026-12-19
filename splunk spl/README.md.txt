# Splunk Exploring SPL

## Overview
This project focuses on exploring and practicing Splunk Search Processing Language (SPL) to search, filter, analyze, and investigate security events and log data.

The goal is to develop practical SPL skills used by SOC Analysts during security monitoring, threat detection, and incident investigation.

## Learning Objectives
- Understand the basics of SPL.
- Search and retrieve events from Splunk indexes.
- Filter events using search conditions.
- Use Boolean operators (`AND`, `OR`, `NOT`).
- Sort and organize search results.
- Select specific fields using `fields`.
- Remove duplicate events using `dedup`.
- Count and analyze events using `stats`.
- Understand time-based searches.
- Practice searching security logs.

## SPL Commands Covered

 Command  Description 
------
 `search`  Search for specific events 
 `fields`  Display selected fields 
 `table`  Organize results into a table 
 `sort`  Sort search results 
 `dedup`  Remove duplicate events 
 `stats`  Calculate statistical values 
 `top`  Display the most common field values 
 `head`  Return the first results 
 `tail`  Return the last results 
 `eval`  Create or modify fields 
 `where`  Filter results using expressions 

## Practical Examples

### 1. Search All Events
```spl
index=main
```

### 2. Filter Failed Logins
```spl
index=main Failed password
```

### 3. Search Using Boolean Operators
```spl
index=main (error OR warning)
```

### 4. Display Specific Fields
```spl
index=main  fields host, source, sourcetype
```

### 5. Count Events by Host
```spl
index=main  stats count by host
```

### 6. Find the Most Common Sources
```spl
index=main  top source
```

### 7. Remove Duplicate Events
```spl
index=main  dedup host
```

## Screenshots

### SPL Search Interface
_Add screenshot here._

### Filtering Events
_Add screenshot here._

### Using Boolean Operators
_Add screenshot here._

### Statistical Analysis
_Add screenshot here._

## Skills Gained
- Splunk SPL fundamentals.
- Log searching and filtering.
- Event analysis.
- Basic security investigation.
- Understanding how SOC analysts use SPL.

## Conclusion
This project demonstrates practical experience with Splunk SPL and provides a foundation for more advanced SIEM searches, security monitoring, and SOC Level 1 investigations.

Platform Splunk Enterprise  
Focus SOC Analyst Level 1  SIEM  
Language Search Processing Language (SPL)

## Screenshots

### 
![Target Application](1.jpg)

### 
![Input Testing](2.jpg)

### 
![Code Injection](3.jpg)

### 
![Result](4.jpg),

### 
![Target Application](5.jpg)

### 
![Input Testing](6.jpg)

### 
![Code Injection](7.jpg)

### 
![Result](8.jpg)

