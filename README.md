# Linux Security Log Analysis

## Overview
This project is based on hands-on labs from the Google Cybersecurity Certificate.

The objective is to analyze Linux system logs to detect suspicious login activity and potential security threats.

## Tools Used
* Linux
* Command Line (grep)
* Log Analysis

## Analysis

The following patterns were identified:

* Multiple failed login attempts
* Repeated login attempts from a single IP address
* Potential brute-force attack behavior

### Screenshot
<img width="539" height="121" alt="failed-login" src="https://github.com/user-attachments/assets/4fd04ad0-9dc4-4464-aa2d-623548ecded8" />

<img width="631" height="135" alt="invalid-user" src="https://github.com/user-attachments/assets/61581b75-b889-42e7-9754-c6f45545d686" />

## Commands Used

grep "Failed password" auth.log  
grep "Invalid user" auth.log  

<img width="577" height="476" alt="log-creation" src="https://github.com/user-attachments/assets/13a34890-625d-4b5f-98e7-51d54d55fe77" />

## Conclusion

The analysis identified suspicious login behavior that may indicate a brute-force attack. Monitoring and blocking the source IP is recommended.

## Key Takeaways

* Learned how to analyze Linux authentication logs  
* Identified patterns of unauthorized access attempts  
* Practiced basic incident detection techniques  
