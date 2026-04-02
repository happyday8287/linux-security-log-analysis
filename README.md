# Linux Security Log Analysis

## Overview
This project is based on hands-on labs from the Google Cybersecurity Certificate.

The objective is to analyze Linux system logs to detect suspicious login activity and potential security threats.

## Tools Used
- Linux
- Command Line (grep)
- Log Analysis

## Analysis

The following patterns were identified:

- Multiple failed login attempts
- Repeated login attempts from a single IP address
- Potential brute-force attack behavior

## Commands Used

grep "Failed password" auth.log  
grep "Invalid user" auth.log  

## Conclusion

The analysis identified suspicious login behavior that may indicate a brute-force attack. Monitoring and blocking the source IP is recommended.

## Key Takeaways

- Learned how to analyze Linux authentication logs  
- Identified patterns of unauthorized access attempts  
- Practiced basic incident detection techniques  
