This app is designed to run on Splunk Search Head(s). It works on both Splunk Enterprise and Splunk Cloud.

### Install MISP42 Technical Add-on
*  Download the TA from splunkbase [splunkbase](https://splunkbase.splunk.com/app/4335/)
*  Install the app on your Splunk Search Head(s): "Manage Apps" -> "Install app from file" and restart Splunk server

### Initial configuration
*  Launch the app (Manage Apps > misp42 > launch app) and go to Configuration tab to create at least one instance for example "misp".`
<img width="971" alt="MISP42 > Configuration > Add" src="https://github.com/user-attachments/assets/9ad86230-6e47-4c57-a484-9846df82361b">
*  Click on "Add" and fill in the form (mandatory fields have a star at the end)
<img width="802" alt="MISP instance form" src="https://github.com/user-attachments/assets/4d384303-8f27-4cc8-9b83-e4d6fb485e6a">

#### Create one entry pointing to your MISP instance
*  Provide a name for example misp to follow the examples provided in this doc
*  Provide the URL to your MISP instance
*  Provide the authkey of a sync user (see below)
*  Check the X509 certificate of the MISP server. If you use a self-signed certificate, uncheck this box - this is not recommended for PRODUCTION.
*  If the MISP server is behind a proxy (from the Splunk server point of view), tick the box and see below how to configure the proxy; otherwise keep this box unchecked.
*  If a client X509 certificate is required to authenticate to the MISP server:
    - Check the box to use it
    - Provide the full path of the certificate on the Splunk server (and ensure the Splunk services have read permissions on the file)