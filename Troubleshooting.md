# Troubleshooting
This guide shows some simple steps for you to follow if you are having trouble accessing OpenMRS or dcm4chee.

## OpenMRS
If you do not see the login page of OpenMRS at:
[http://localhost:8080/openmrs/](http://localhost:8080/openmrs/)

check if the VM is running:
```bash
vagrant status
```

if the VM is not running start it:
```bash
vagrant up
```

login to the VM using vagrant:
```bash
vagrant ssh
```

check if tomcat is running:
```bash
sudo service tomcat7 status
```

if tomcat is not running start it:
```bash
sudo service tomcat7 start
```

## dcm4chee
If you cannot access the dcm4chee web UI at:
* [http://localhost:8081/jmx-console/](http://localhost:8081/jmx-console/)
* [http://localhost:8081/dcm4chee-web3/](http://localhost:8081/dcm4chee-web3/)

check if the VM is running:
```bash
vagrant status
```

if the VM is not running start it:
```bash
vagrant up
```

login to the VM using vagrant:
```bash
vagrant ssh
```

check if dcm4chee is running:
```bash
sudo service dcm4chee status
```

if dcm4chee is not running start it:
```bash
sudo service dcm4chee start
```
