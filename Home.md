# Welcome to the Splunk-Data-Ingest-Reduction wiki!

***

## Precautions:
1. Removing data prior to ingestion will raise eyebrows with compliance auditors and has a very high potential to fail compliance audits.
> * **Document all data removal reasons.**  Include the data source, reason for removal and have official signatures by accountable stakeholders.
### Example:
* **Title:** Remove Google DNS traffic from firewall syslog.
* **Data Source(s):** Firewall Traffic Syslog
* **Remove:** dest_port=53, dest_ip=8.8.8.8, dest_ip=8.8.4.4, dest_ip=8.4.4.4 firewall syslog events.
* **Reason:** These are benign, normal firewall events, high volume, requires large amounts of storage and not required for Security use cases
* **Risk(s):** None.
* **Signatures:** <insert Employee names, email addresses and date of signatures>

***

## "Best" Practices
* Ingest ALL events into Splunk first, then determine which events can safely be removed after carefully vetting.
* Splunk UF using the Splunk Add-on for Windows (Splunk_TA_Windows), by default will ingest all historical Application, Security and System Event Logs that currently reside on the Windows Host.  (see https://github.com/PMJeffery/splunk4windows for pre-configured inputs)
* Splunk UF using the Splunk Add-on for \*nix (Splunk_TA_Nix), by default will ingest all historical log files in various folders when enabled that currently reside on the \*nix Host.  
* Firewall syslog is a LIVE data stream, so it would be smart to ingest at least 1 week's worth of syslog.

***

## Reasons for Data Reduction
1. Why keep data events that are not **REQUIRED**
2. Storing unneeded data events increases storage amounts
3. Save on Splunk Licensing to ingest more meaningful and important data sources.

***

## Methodologies for Determining what Data Events are Required or Necessary
### Validate inputs.conf enabled settings
* Review inputs.conf to see what data is being pushed to Splunk.

* **Windows Event Logs** Determine which EventIDs/EventCodes should only be brought into Splunk.  A fantastic resource by the [Joint Sigint Cyber Unit of the Netherlands](https://github.com/JSCU-NL/logging-essentials) has an amazing collection of Windows Event IDs that should be collected.  They also provide GPO configs to enable them.

Sample SPL (depending upon amount of ingested events, this search can take a few minutes to run):

index=wineventlog daysago=7
| fields EventCode EventCodeDescription host
| stats count by EventCode EventCodeDescription
| sort -count


* https://user-images.githubusercontent.com/20860518/128610030-32ea6db1-f3c0-43a7-9abd-93a986bce5ee.png