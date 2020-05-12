Note that you will need to connect to agent machine, ssh or screen share.
 
```shell
# find running process
ls -al

# run start script
sudo scripts/start.sh

# if port 8088 is used, find the process and kill it
lsof -i :8088
kill -TERM <pid>

# if not working, reboot
sudo reboot
```