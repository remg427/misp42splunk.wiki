This app is designed to run on Splunk Search Head(s). It works on both Splunk Enterprise and Splunk Cloud.

## Install MISP42 Technical Add-on
*  Download the TA from splunkbase [splunkbase](https://splunkbase.splunk.com/app/4335/)
*  Install the app on your Splunk Search Head(s): "Manage Apps" -> "Install app from file" and restart Splunk server

## Initial configuration
MISP42 needs to have at least one instance configured on the Splunk Search Head by a Splunk admin.  

The MISP42 custom commands or alert actions can be used by any Splunk user **provided that the user has the capability `list_storage_passwords` (MISP42 needs to retrieve the secrets).  

*  Launch the app (Manage Apps > MISP42 > launch app) and go to Configuration tab to create at least one instance for example "misp".`
<img width="971" alt="MISP42 > Configuration > Add" src="https://github.com/user-attachments/assets/9ad86230-6e47-4c57-a484-9846df82361b">

*  Click on "Add" and fill in the form
<img width="802" alt="MISP instance form" src="https://github.com/user-attachments/assets/4d384303-8f27-4cc8-9b83-e4d6fb485e6a">

### Create one entry pointing to your MISP instance

*  **Provide a name** for example misp to follow the examples provided in this doc
*  **Provide the URL** to your MISP instance
*  **Provide the MISP Auth Key** of a sync user (see below)
*  Check the X509 certificate of the MISP server. If you use a self-signed certificate, uncheck this box - this is not recommended for PRODUCTION.
*  If the MISP server is behind a proxy (from the Splunk server point of view), tick the box and see below how to configure the proxy; otherwise keep this box unchecked.
*  If a client X509 certificate is required to authenticate to the MISP server:
    - Check the box to use it
    - Provide the full path of the certificate on the Splunk server (and ensure the Splunk services have read permissions on the file)

### MISP Auth Keys

There are two API auth keys management mechanisms in MISP, the default basic (one API key per user) and [**advanced**](https://www.circl.lu/doc/misp/automation/#creating-an-automation-key-using-advanced-authkeys). They are [mutually exclusive](
https://github.com/MISP/MISP/issues/7717#issuecomment-911387416).  

MISP42 has been validated using advanced mechanism to generate an AuthKey for an account that has the role ["sync"](https://www.circl.lu/doc/misp/general-concepts/#sync-user) 

### Configure a proxy

If the MISP server **from the Splunk Search Head server** is behind a proxy, use the tab "**Proxy**" to configure it.  Caution: this configuration is required for MISP42 to work properly regardless of the proxy settings at the server level (The configuration is on MISP42 context only).  
<img width="656" alt="MISP42 Proxy settings" src="https://github.com/user-attachments/assets/c890e005-9379-4add-a976-82296859bb5a">

## Troubleshooting

If you experience issues, 
*  set the logging level to DEBUG. (please note that sensitive data such as passwords and API keys set in MISP42 configuration steps are redacted in logs).  
<img width="479" alt="MISP42 logging level" src="https://github.com/user-attachments/assets/e5dbc648-7613-4083-abce-8218d378b4c8">  

*  run the custom commands from a Splunk search (not on the prepared dashboards) so it is easy to inspect the Splunk jobs.  
<img width="296" alt="Splunk inspect job option" src="https://github.com/user-attachments/assets/9b0c662b-c1ba-4bc0-a8c5-9d58905d6253">  

*  On top of the popup windows, there is a link to the search logs.  
<img width="503" alt="Inspect job > Search logs" src="https://github.com/user-attachments/assets/2249c68f-f372-4648-8458-5cab6ab92883">  
 
*  The search logs related to a MISP42 custom command contain log records in the form [AB-123]  



