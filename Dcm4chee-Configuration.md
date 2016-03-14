# Dcm4chee Configuration
Follow all the steps exactly as shown in the images to configure the connection between the OpenMRS radiology module and dcm4chee and to setup the DICOM web viewer weasis in dcm4chee.

Go to [http://localhost:8081/jmx-console/](http://localhost:8081/jmx-console/) and login as the default admin user
* username: `admin`
* password: `admin`

## Setup Weasis
To configure weasis as the DICOM web viewer used by dcm4chee go to section **dcm4chee.web** [service=WebConfig](http://localhost:8081/jmx-console/HtmlAdaptor?action=inspectMBean&name=dcm4chee.web%3Aservice%3DWebConfig) and set
* WebviewerNames: `weasis`
* WebviewerBaseUrls: `weasis:/weasis-pacs-connector/viewer`

[[images/dcm4chee-configuration/weasis.png]]


## Setup Connection With OpenMRS Radiology Module
To connect the OpenMRS radiology module with dcm4chee you need to

### Add New AET
Add the radiology module as DICOM Application Entity at [http://localhost:8081/dcm4chee-web3/](http://localhost:8081/dcm4chee-web3/) under the tab *Application Entities*

[[images/dcm4chee-configuration/ae-config.png]]

Select **New AET** and enter:
* Title: `RADIOLOGY_MODULE`
* Type: `-`
* Hostname: `localhost`
* Port: `11114`
* Description (optional): `OpenMRS Radiology Module`
* Installed (optional): enable

[[images/dcm4chee-configuration/ae-config-new.png]]

### Setup DICOM MPPS Forwarding
To configure DICOM MPPS message forwarding to the OpenMRS radiology module go to section **dcm4chee.archive** [service=MPPSScu](http://localhost:8081/jmx-console/HtmlAdaptor?action=inspectMBean&name=dcm4chee.archive%3Aservice%3DMPPSScu) and set
* ForwardingRules: `[calling!=RADIOLOGY_MODULE]RADIOLOGY_MODULE`

[[images/dcm4chee-configuration/mpps-forwarding.png]]