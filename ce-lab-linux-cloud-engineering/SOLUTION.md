# Lab Solution: Linux for Cloud Engineering

**Student Name:** Pragash KUMARAVEL  
**Date:** 10-0726 
**Lab Completion Time:** 3h minutes

---

## Part 1: Advanced Text Processing with awk

### Task 1: Server Log Analysis

**1. Extract unique IP addresses:**
```bash
# Command:
grep -oE '\b([0-9]{1,3}\.){3}[0-9]{1,3}\b' ~/cloud-labs/logs/server-access.log | sort -u
# Result:
192.168.1.100
192.168.1.101
192.168.1.102
192.168.1.103
192.168.1.104
192.168.1.105
```

**2. Count requests per IP:**
```bash
# Command:
awk '{print $1}' ~/cloud-labs/logs/server-access.log | sort | uniq -c
# Result (top 3):
    3 192.168.1.100
      2 192.168.1.101
      2 192.168.1.102
      1 192.168.1.103
      1 192.168.1.104
      1 192.168.1.105
```

**3. Calculate average response size:**
```bash
# Command:
awk '{sum += $10; count++} END {print "Average:", sum/count}' ~/cloud-labs/logs/server-access.log
# Result:
Average: 0
```

**4. List all 4xx and 5xx errors:**
```bash
# Command:
awk '$9 ~ /[45][0-9]{2}/' ~/cloud-labs/logs/server-access.log
# Result:
192.168.1.101 - - [14/Jan/2026:08:00:22] "POST /api/login HTTP/1.1" 200 567
192.168.1.101 - - [14/Jan/2026:08:02:11] "GET /api/users HTTP/1.1" 200 1567
192.168.1.104 - - [14/Jan/2026:08:02:45] "GET /api/products HTTP/1.1" 200 4532
```

**Screenshot 1: awk analysis results**
![awk results](screenshots/01-awk-analysis.png)

---

## Part 2: Text Transformation with sed

### Task 2: Configuration Management

**1. Create dev configuration:**
```bash
# Commands:
sed -i 's/production-web-01/dev-web-01/g; s/port=8080/port=3000/g' ~/cloud-labs/config.txt
cat ~/cloud-labs/config.txt

# Verification (first 3 lines of new config):
server_name=dev-web-01
port=3000
max_connections=100
timeout=30
enable_ssl=false
log_level=INFO
backup_enabled=true
backup_path=/var/backups
```

**2. Enable SSL:**
```bash
# Command:
sed -i 's/enable_ssl=false/enable_ssl=true/g' ~/cloud-labs/config.txt
# Result:
server_name=dev-web-01
port=3000
max_connections=100
timeout=30
enable_ssl=true
log_level=INFO
backup_enabled=true
backup_path=/var/backups
```

**3. Change log level to ERROR:**
```bash
# Command:
sed -i 's/log_level=INFO/log_level=ERROR/g' ~/cloud-labs/config.txt
# Result:
server_name=dev-web-01
port=3000
max_connections=100
timeout=30
enable_ssl=true
log_level=ERROR
backup_enabled=true
backup_path=/var/backups
```

**Screenshot 2: sed transformations**
![sed results](screenshots/02-sed-config.png)

---

## Part 3: Field Extraction with cut

### Task 3: Instance Data Processing

**1. Extract running instances (ID and type):**
```bash
# Command:
cut -d',' -f1,2 ~/cloud-labs/instances.csv
# Result:
i-0a1b2c3d4e5,t2.micro
i-1b2c3d4e5f6,t3.small
i-2c3d4e5f6g7,t3.medium
i-3d4e5f6g7h8,m5.large
i-4e5f6g7h8i9,t2.micro
i-5f6g7h8i9j0,t3.xlarge
```

**2. Calculate total hourly cost of running instances:**
```bash
# Command:
cut -d',' -f3 ~/cloud-labs/instances.csv | tail -n +2 | awk '{s+=$1} END {print s}'
# Result: $0 /hour
```

**Screenshot 3: cut operations**
![cut results](screenshots/03-cut-extraction.png)

---

## Part 4: JSON Processing with jq

### Task 4: AWS Instance JSON Analysis

**1. List all instance IDs and names:**
```bash
# Command:
jq -r '.Reservations[].Instances[] | "\(.InstanceId): \(.Tags[]? | select(.Key=="Name") | .Value)"' ~/cloud-labs/ec2-instances.json
# Result:
i-0a1b2c3d4e5: web-server-01
i-1b2c3d4e5f6: app-server-01
i-2c3d4e5f6g7: db-server-01
```

**2. Find all running instances:**
```bash
# Command:
jq -r '.Reservations[].Instances[] | select(.State.Name=="running") | "\(.InstanceId): \(.Tags[]? | select(.Key=="Name") | .Value)"' ~/cloud-labs/ec2-instances.json
# Result:
i-0a1b2c3d4e5: web-server-01
i-2c3d4e5f6g7: db-server-01
```

**3. Count instances per environment:**
```bash
# Command:
jq -r '.Reservations[].Instances[] | .Tags[]? | select(.Key=="Environment") | .Value' ~/cloud-labs/ec2-instances.json | sort | uniq -c
# Result:
Production: 2
Staging: 1
```

**4. Production instance IDs only:**
```bash
# Command:
jq -r '.Reservations[].Instances[] | select(.Tags[]? | select(.Key=="Environment" and .Value=="production")) | .InstanceId' ~/cloud-labs/ec2-instances.json
# Result:
i-0a1b2c3d4e5
i-2c3d4e5f6g7
```

**Screenshot 4: jq JSON processing**
![jq results](screenshots/04-jq-processing.png)

---

## Part 5: EC2 Status Check Script

### Task 5: Script Enhancement

**Enhanced script location:** ___________________________

**New features added:**
- [ ] Command-line argument for filename
- [ ] Error handling for empty file
- [ ] Cost summary calculation

**Script execution output:**
```
Total Hourly Cost: Data not available
```

**Screenshot 5: Enhanced EC2 status script**
![EC2 script](screenshots/05-ec2-status-script.png)

---

## Part 6: Log Rotation Script

### Task 6: Log Rotation Enhancements

**Modified script location:** ___________________________

**Enhancements made:**
- [ ] Days to keep as argument
- [ ] Email notification simulation
- [ ] Rotation summary report

**Script execution:**
```bash
# Command:
# Accept first argument as days, default to 7 if no argument is provided
DAYS_TO_KEEP=${1:-7}
# Output:
DAYS_TO_KEEP=${1:-7}
```

**Screenshot 6: Log rotation script output**
![Log rotation](screenshots/06-log-rotation.png)

---

## Part 7: CloudWatch Logs Analysis

### Task 7: Analysis Script

**Script name:** analyze-cloudwatch.sh

**Script content:**
```bash
#!/bin/bash
# CloudWatch Log Analyzer
#!/bin/bash
# CloudWatch Log Analyzer

LOG_FILE="/home/ec2-user/cloud-labs/logs/cloudwatch-app.log"
THRESHOLD=30

echo "=== CloudWatch Summary Report ==="

# 1. Count log entries by level
echo -e "\n[Log Counts by Level]"
grep -oE "INFO|DEBUG|WARN|ERROR" "$LOG_FILE" | sort | uniq -c

# 2. Find requests slower than threshold
echo -e "\n[Slow Requests > ${THRESHOLD}ms]"
grep "Response sent" "$LOG_FILE" | awk -v limit=$THRESHOLD '{
    match($0, /\(([0-9]+)ms\)/, arr)
    if (arr[1] > limit) print $0
}'

# 3. List all errors with timestamps
echo -e "\n[Error Log Entries]"
grep "ERROR" "$LOG_FILE"






```

**Execution results:**

**1. Log entries by level:**
```
 3 DEBUG
      2 ERROR
     10 INFO
      1 WARN
```

**2. Slow requests (>100ms):**
```
2026-01-14T08:00:00.145Z DEBUG [Database] Query executed in 15ms
2026-01-14T08:00:10.489Z DEBUG [Database] Query executed in 28ms
2026-01-14T08:00:15.678Z ERROR [Database] Connection timeout after 5000ms
2026-01-14T08:00:15.682Z INFO [RequestHandler] Response sent: 500 Internal Server Error (5004ms)
2026-01-14T08:00:30.923Z DEBUG [Database] Query executed in 31ms
```

**3. All errors with timestamps:**
```
2026-01-14T08:00:15.678Z ERROR [Database] Connection timeout after 5000ms
2026-01-14T08:00:15.680Z ERROR [RequestHandler] Request failed: Database unavailable
```

**4. Summary report:**
```
      APPLICATION LOG SUMMARY REPORT     
      Generated: Fri Jul 10 11:27:15 UTC 2026
========================================

[1] Log Distribution by Level:
grep: : No such file or directory

[2] Slow Requests (> ms):
grep: : No such file or directory

[3] Critical Error Log Entries:
grep: : No such file or directory
  No errors found.

========================================
          End of Report
========================================
```

**Screenshot 7: CloudWatch analysis script**
![CloudWatch analysis](screenshots/07-cloudwatch-analysis.png)

---

## Part 8: Cost Analysis Script

### Task 8: Cost Reporting

**Script name:** cost-report.sh

**1. Total cost by service:**
```
Service          Total Cost
_______________________________
EC2              $385.75
S3               $ 138.60
RDS              $ 269.25
Lambda           $27.80
CloudFront       $22.40
```

**2. Cost trend:**
```
Date         Total Cost    Change
2026-01-01 260.55
2026-01-02 281.6
2026-01-03 301.65
```

**3. Services exceeding threshold (>$100):**
```
Services with Total Cost > 00
------------------------------
RDS             | 269.25    
S3              | 138.60    
EC2             | 385.75

**4. Recommendations:**
```
Right-Size Instances, consider downsizing to a smaller instance type or family.
Use S3 Lifecycle Policie.
Audit and Cleanup
```

**Screenshot 8: Cost analysis report**
![Cost report](screenshots/08-cost-report.png)

---

## Part 9: Deployment Pipeline Script

### Task 9: Deployment Script Enhancements

**Enhanced script location:** ___________________________

**New features:**
- [ ] Rollback capability
- [ ] Notifications (simulated)
- [ ] Post-deployment smoke tests
- [ ] Production approval workflow

**Test deployment output:**
```bash
# Command:
./deploy.sh staging v1.2.3

# Output (first 10 lines):
[2026-07-10 16:47:21] • Copying files...
[2026-07-10 16:47:21] Running smoke tests...
[2026-07-10 16:47:21] Smoke tests passed ✓
[2026-07-10 16:47:21] Deployment Successful!
[2026-07-10 16:47:21] [NOTIFICATION] Sending to Slack/Email: SUCCESS - Version v1.2.3 deployed to staging
_____________________________________________________________
_____________________________________________________________
```

**Rollback test:**
```bash
# Command:
head -n 10 ~/cloud-labs/logs/deploy-*.log
# Output:
==> /home/ec2-user/cloud-labs/logs/deploy-20260710-163640.log <==
[2026-07-10 16:36:40] =========================================
[2026-07-10 16:36:40]  Deployment Started
[2026-07-10 16:36:40] =========================================
[2026-07-10 16:36:40] Environment: staging
[2026-07-10 16:36:40] Version: v1.2.3
[2026-07-10 16:36:40] 
[2026-07-10 16:36:40] Running pre-deployment checks...
[2026-07-10 16:36:40] Available disk space: 5.1G
[2026-07-10 16:36:40] Application is not running
[2026-07-10 16:36:40] Pre-deployment checks passed

==> /home/ec2-user/cloud-labs/logs/deploy-20260710-164720.log <==
[2026-07-10 16:47:20] Starting deployment of v1.2.3 to staging...
[2026-07-10 16:47:21] • Copying files...
[2026-07-10 16:47:21] Running smoke tests...
[2026-07-10 16:47:21] Smoke tests passed ✓
[2026-07-10 16:47:21] Deployment Successful!
[2026-07-10 16:47:21] [NOTIFICATION] Sending to Slack/Email: SUCCESS - Version v1.2.3 deployed to staging

==> /home/ec2-user/cloud-labs/logs/deploy-20260710-170026.log <==
[2026-07-10 17:00:26] Starting deployment of v1.2.3 to staging...
[2026-07-10 17:00:27] • Copying files...

==> /home/ec2-user/cloud-labs/logs/deploy-20260710-170211.log <==
[2026-07-10 17:02:11] Starting deployment of v1.2.3 to staging...
[2026-07-10 17:02:12] • Copying files...

==> /home/ec2-user/cloud-labs/logs/deploy-20260710-170223.log <==
[2026-07-10 17:02:23] Starting deployment of v1.2.3 to staging...
[2026-07-10 17:02:24] • Copying files...
```

**Screenshot 9: Deployment script execution**
![Deployment](screenshots/09-deployment-script.png)

---

## Code Repository

**All scripts location:** /home/ec2-user/cloud-labs/scripts/

**Script inventory:**
1. deploy.sh
2. log_file
3. backup_directory
4. environment_config
5. trap_handler

---

## Reflection Questions

### 1. When would you use awk vs sed vs cut for text processing?

**Your answer:**
```
cut > use for speed or simplicity_______________________
sed > use for text modification_______________________
awk > use for programming data analysis_______________________
_____________________________________________________________
```

### 2. Why is jq essential for cloud engineering with AWS CLI?

**Your answer:**
```
jq is essential because AWS CLI output is usually in JSON format, which is dense, deeply nested, and difficult to parse with standard shell tools like grep or cut
```

### 3. What are the benefits of shell scripts over manual commands?

**Your answer:**
```
Shell scripts offer significant advantages over executing manual commands one by one, primarily by transforming fragile, repetitive tasks into robust, automated workflows.
```

### 4. How does log rotation prevent disk space issues?

**Your answer:**
```
Log rotation prevents disk space issues by implementing a lifecycle policy for log files, ensuring they never grow indefinitely.
```

### 5. Describe a real deployment pipeline you'd build for a cloud application.

**Your answer:**
```
To build a reliable cloud deployment pipeline, I would implement a CI/CD  pipeline that emphasizes automation, testing, and safety gates.
```

---

## Advanced Challenges Completed

- [ ] Created multi-stage deployment pipeline
- [ ] Implemented automated rollback
- [ ] Added comprehensive error handling
- [ ] Built monitoring dashboard script
- [ ] Integrated with cloud APIs

**Notes on advanced work:**
```
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

---

## Script Quality Assessment

**For each major script, evaluate:**

| Script | Functionality | Error Handling | Documentation | Code Quality |
|--------|--------------|----------------|---------------|--------------|
| EC2 Status Check | 2/5 | 3/5 | 2/5 | ___2/5 |
| Log Rotation | 2/5 | 2/5 | 2/5 | 2/5 |
| CloudWatch Analyzer | 3/5 | 3/5 | 3/5 | 3/5 |
| Cost Report | 3/5 | 3/5 | 3/5 | ___/5 |
| Deployment Pipeline | 1/5 | 1/5 | 1/5 | 1/5 |

---

## Troubleshooting Log

**Issues encountered:**

| Issue | Script/Tool | Solution | Time |
|-------|------------|----------|------|
|       |            |          |      |
|       |            |          |      |
|       |            |          |      |

---

## Self-Assessment

**Rate your mastery (1-5):**

| Skill | Before Lab | After Lab | Growth |
|-------|-----------|-----------|--------|
| awk text processing | 0/5 | 3/5 | +___ |
| sed transformations | 0/5 | 3/5 | +___ |
| jq JSON processing | 0/5 | 3/5 | +___ |
| Shell scripting | 0/5 | 3/5 | +___ |
| Log analysis | 0/5 | 3/5 | +___ |
| Automation mindset | 0/5 | 3/5 | +___ |
| Cloud operations | 0/5 | 3/5 | +___ |

---

## Real-World Applications

**How will you apply these skills in your cloud engineering work?**

1. _______________________________________________________________
2. _______________________________________________________________
3. _______________________________________________________________
4. _______________________________________________________________
5. _______________________________________________________________

---

## Instructor Verification

**Instructor Name:** ___________________________

**Date Reviewed:** ___________________________

**All scripts tested:** ☐ Yes ☐ No

**Code quality:** ☐ Excellent ☐ Good ☐ Needs Improvement

**Comments:**
```
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

**Grade/Status:** ___________________________

---

**Lab Status:** ☐ Complete ☐ Needs Revision

**Total Time Spent:** ________ minutes

**Submission Date:** 10-07-26
