## Organizing Logs
- On Log01 comment the lines in /etc/rsyslog.conf

![](https://user-images.githubusercontent.com/62860262/107230349-f8111700-69ec-11eb-978d-9f6fbeb0f74a.png)
- On log01 create a file called /etc/rsyslog.d/03-sec350.conf
![](https://user-images.githubusercontent.com/62860262/107230523-2ee72d00-69ed-11eb-9251-53ac1d22b4f6.png)

You can also wget it; wget http://10.0.17.3/sec350/03-sec350.conf
- Make sure the file is in /etc/rsyslog.d/ directory
- restart rsyslog service on log01 and the run the following test
- On web01 run the comand: 
    - logger -t SEC350 Testing from web01 to log01 with custom rsyslog config
- On log01 you can run ls -lR --color /var/log/remote-syslog/
    - On log01 run: cat /var/log/remote-syslog/web01-jahseem/2021.02.10.SEC350.log
## Authpriv Logging
- In order to add logging with web01, you need to allow authentication messages to be sent
     - user.notice    @172.16.50.5
     - authpriv.*     @172.16.50.5

- For testing, ssh from rw01 to web01 and type the password in wrong.
- On log01 run: ls -l /var/log/remote-syslog/web01-jahseem/
    - cat the sshd log: cat /var/log/remote-syslog/web01-jahseem/*sshd*.log
## Fw01 Authpriv
- We are going to send authentication messages from fw01 to log01
    - In configure mode use: set system syslog host 172.16.50.5 facility authpriv level info
    - commit it,save it
- Leave vyos until prompted to login again and then have one failed logon attempt. 
- On log01 install the tree package:
    - yum install tree -y
    - Then tree the remote-syslog directory tree /var/log/remote-syslog/
    - To check the login log contents cat the *login.log located in
        > cat /var/log/remote-syslog/fw01-jahseem/*login.log
## Splunk
- On log01 wget splunk 
    - wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm
- You need to rpm -ivh splunk-8.0.5.rpm
    - Starting splunk we cd /opt/splunk/bin 
    - ./splunk start --accept-license
    - ./splunk enable boot-start
- Add port 8000/tcp to the firewall:
    - firewall-cmd --add-port=8000/tcp --permanent 
    - firewall-cmd --reload
- http://192.168.50.5 on rw01 should bring up the Splunk webserver.

## SSH login Fw01
- go into config mode
- type in set service ssh listen-address 10.0.17.118
- commit/save
