# Create backup directory if it does not exist

```bash
#!/bin/bash  
JENKINS_HOME="/var/lib/jenkins"   
BACKUP_DIR="/opt/jenkins-backups"   
LOG="/root/Test-backup/log/log.txt"   
SUCESS="/root/Test-backup/log/sucess.txt"   
DATE=$(date +%Y%m%d_%H%M%S)  
BACKUP_FILE="$BACKUP_DIR/jenkins-backup-$DATE.tar.gz"

#Disk space checking   
Total_diskspace_available=$(df | grep /dev/mapper/almalinux-root | awk '{print $4}')   
echo "$DATE-Total Disk Space $Total_diskspace_available" >> "$SUCESS"

Total_space_Jenkins_home_dir=$(du -sc /var/lib/jenkins/ 2>/dev/null | grep "total" | awk '{print $1}')   
echo "$DATE-Total_space_Jenkins_home_dir $Total_space_Jenkins_home_dir" >> "$SUCESS"

Difference=$(( (Total_diskspace_available - Total_space_Jenkins_home_dir) / (1024*1024) ))   
echo "$DATE-Difference $Difference GB" >> "$SUCESS"

if [ "$Difference" -ge 1 ]; then  
  
# Create backup directory if it does not exist   
if [ -d "$BACKUP_DIR" ]; then   
    echo "$DATE Backup directory exists" >> "$LOG"   
else   
    mkdir -p "$BACKUP_DIR"   
    echo "$DATE Backup directory created" >> "$SUCESS"   
fi   
  
# Stop Jenkins   
if sudo systemctl stop jenkins; then   
    echo "$DATE Jenkins stopped successfully" >> "$SUCESS"   
else   
    echo "$DATE Failed to stop Jenkins" >> "$LOG"   
    exit 1   
fi

# Wait for Jenkins to completely stop  
sleep 5

# Verify Jenkins is stopped  
if systemctl is-active --quiet jenkins; then  
    echo "$DATE Jenkins is still running after stop command" >> "$LOG"  
    exit 1  
fi  
  
# Create compressed archive   
echo "creating tar file" >> "$SUCESS"   
START_TIME=$(date +"%H:%M:%S")   
START_SECONDS=$(date +%s)   
echo "Start time $START_TIME time" >> "$SUCESS"

# Create backup  
tar czf "$BACKUP_FILE" \  
    --exclude="$JENKINS_HOME/.cache" \  
    --exclude="$JENKINS_HOME/caches" \  
    --exclude="$JENKINS_HOME/workspace" \  
    -C "$(dirname "$JENKINS_HOME")" \  
    "$(basename "$JENKINS_HOME")" >> "$SUCESS" 2>> "$LOG"

# Store tar exit status immediately  
TAR_STATUS=$?

if [ "$TAR_STATUS" -eq 0 ]; then

    echo "$DATE Jenkins backup created successfully" >> "$SUCESS"   
  
    END_TIME=$(date +"%H:%M:%S")   
    END_SECONDS=$(date +%s)   
    echo "End time is $END_TIME time" >> "$SUCESS"   
  
    TOTAL_MINUTES=$(( (END_SECONDS - START_SECONDS) / 60 ))    
    echo "$DATE Backup total time: $TOTAL_MINUTES minutes" >> "$SUCESS"

else   
  
    echo "$DATE Jenkins backup creation failed. Tar exit code: $TAR_STATUS" >> "$LOG"   
  
    # Start Jenkins again before exiting   
    sudo systemctl start jenkins   
  
    exit 1   
fi   
  
# Start Jenkins   
if sudo systemctl start jenkins; then   
    echo "$DATE Jenkins started successfully" >> "$SUCESS"   
else   
    echo "$DATE Jenkins failed to start" >> "$LOG"   
    exit 1   
fi   
  
# Display backup information   
echo "Backup created: $BACKUP_FILE" >> "$SUCESS"   
echo "Size: $(du -h "$BACKUP_FILE" | cut -f1)" >> "$SUCESS"

# Copy backup to remote server   
scp "$BACKUP_FILE" backupserver:/root/jenkins_backup/

if [ $? -eq 0 ]; then

    echo "$DATE Backup copied successfully." >> "$SUCESS"

    # Delete only the backup that was successfully copied   
    rm -f "$BACKUP_FILE"   
  
    echo "$DATE Local backup deleted." >> "$SUCESS"   
else  
  
    echo "$DATE Backup copy failed. Local backup retained." >> "$LOG"   
fi

else  
    echo "space is not enough <$Difference GB" >> "$LOG"  
fi
```
