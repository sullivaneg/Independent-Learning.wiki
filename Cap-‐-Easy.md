### Task 1: How many TCP ports are open?
' nmap -p- 10.10.10.245 '    
**Answer:** 3
### Task 2: After running a "Security Snapshot", the browser is redirected to a path of the format /[something]/[id], where [id] represents the id number of the scan. What is the [something]?
**Answer:** data
### Task 3: Are you able to get to other users' scans?
1. Tried 10.10.10.245/data/2 and /3
2. My snapshot was /1 so the previous one should be /0. 
3. 10.10.10.245/data/0
4. Download file
5. Open in Wireshark
This is example of IDOR.    
 
**Answer:** Yes
### Task 4: What is the ID of the PCAP file that contains sensative data?
**Answer:** 0
### Task 5: Which application layer protocol in the pcap file can the sensetive data be found in?
**Answer:** FTP
### Task 6: We've managed to collect nathan's FTP password. On what other service does this password work?
**Answer:** SSH

###Submit Flag

###Task 8: What is the full path to the binary on this machine has special capabilities that can be abused to obtain root privileges?
1. 