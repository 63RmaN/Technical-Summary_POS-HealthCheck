# Technical-Summary_POS-HealthCheck
The provided PowerShell script is a modular health-monitoring framework designed specifically for the Windows 11 POS environment. It establishes a "Silent Operator" approach—gathering critical system data overnight without interfering with store operations.

Key Architectural Features
•	Modular Design: The script is organized into five distinct "Health Modules" (Storage, Performance, OS/Security, Services, and Network). This allows us to scale the complexity of individual checks (e.g., adding deep SMART disk analytics) without rewriting the core engine.
•	Automated Lifecycle Management: To prevent storage bloat on POS terminals, the script includes a built-in 31-day auto-purge logic. It identifies and removes legacy logs during every execution cycle, ensuring the C:\temp\ directory remains clean.
•	Structured Intelligence (JSON): Unlike standard text logs, this script outputs data in JSON format. This makes the data "machine-readable," allowing us to easily feed these logs into future dashboards (like Power BI or Splunk) for trend analysis across the entire store fleet.
•	Traffic Light Alerting: The framework is built around the Green/Yellow/Red classification system. It is designed to evaluate specific thresholds (e.g., Disk Space < 10% = Yellow) and bubble up a single "OverallStatus" for quick review by the Infrastructure team.
Current Implementation Status
•	Version: 1.0 (Framework Build)
•	Deployment Ready: The script is safe to include in the base image (windows image). It establishes the folder structures, the log retention policy, and the data schema.
•	Next Phase: We are now prepared to populate the placeholder sections with active monitoring commands (e.g., Get-PhysicalDisk, Get-Service, and network latency tests) based on the finalized threshold requirements.
________________________________________
How this meets the Project Objectives
•	Standardization: Every POS terminal will run the exact same logic, creating a consistent baseline.
•	Proactive vs. Reactive: By capturing "Yellow" conditions (like predictive disk failure) overnight, we can schedule maintenance before the terminal fails during a transaction.
•	Lightweight Execution: The script utilizes native PowerShell and WMI/CIM providers, requiring no third-party agents or heavy installations on the POS hardware.

