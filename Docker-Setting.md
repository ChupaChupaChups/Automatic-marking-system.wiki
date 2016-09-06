Docker Setting (Ubuntu 16.04)

1. sudo apt install docker.io

2. sudo service docker stop

3. sudo vim /lib/systemd/system/docker.service

   ExecStart modify

   /usr/bin/docker daemon -H tcp://ipv4:port

4. sudo systemctl daemon-reload

5. sudo service docker restart