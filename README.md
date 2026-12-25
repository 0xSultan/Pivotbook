# Pivotbook

An interactive query builder for investigations in Kibana. Fill in what you know and get ready ES|QL and KQL queries.

**[Open Pivotbook](https://pivotbook.vercel.app)** in your browser, or **[download pivotbook.html](pivotbook.html)** to use it offline.

![Pivotbook walkthrough](pivotbook.gif)

Start from a host, user, IP, process, hash, cloud account, or from a MITRE ATT&CK tactic. Copy the query or open it in Kibana. Each one explains what a hit looks like and where to pivot next.

- 123 queries for Windows, Active Directory, Linux, Kubernetes, web logs, Entra ID and Azure
- Paste the index list or one event from Kibana and the setup fills itself
- Paste the event types your SIEM holds and each query says if it can answer, with a list of what to turn on
- Field names and indexes you can change to match your data
- Case log and findings timeline, with export
- Runs in the browser. Nothing you type is sent anywhere

Tested on Elastic 9.1 with Sysmon, Windows Security, Linux, Kubernetes, IIS and Azure logs.

