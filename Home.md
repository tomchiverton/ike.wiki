## Basic start up script

```
#make sure the daemon is running
ps -eaf|grep iked|grep -v grep ; if [ $? -eq 1 ] ; then sudo snap run ike-qt-lts.iked;echo done; fi ; 

# then start the GUI
/snap/bin/ike-qt-lts.qikea

# Or use a profile from the command line
/snap/bin/ike-qt-lts.ikec -r "ipsec-users-3" -a -u your-user-name -p your-password
```