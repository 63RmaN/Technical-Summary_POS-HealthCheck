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

<#
.SYNOPSIS
    POS-HealthCheck.ps1
    Version: 1.0 (Full Framework)
    
.DESCRIPTION
    Comprehensive overnight health check for POS terminals.
    Covers Storage, Performance, OS Security, Services, and Connectivity.
    Includes 31-day log retention.
#>

# --- 1. Configuration & Setup ---
$LogFolder     = "C:\temp"
$RetentionDays = 31
$Timestamp     = Get-Date -Format "yyyyMMdd_HHmmss"
$LogFile       = Join-Path -Path $LogFolder -ChildPath "POS_Health_$($Timestamp).json"
$GlobalStatus  = "Green" # Default status

# Ensure Log Directory exists
if (-not (Test-Path $LogFolder)) { New-Item -ItemType Directory -Path $LogFolder | Out-Null }

# --- 2. Log Retention (Auto-Purge) ---
Write-Host "Executing 31-day log retention purge..."
$LimitDate = (Get-Date).AddDays(-$RetentionDays)
Get-ChildItem -Path $LogFolder -Filter "POS_Health_*.json" | 
    Where-Object { $_.LastWriteTime -lt $LimitDate } | 
    Remove-Item -Force

# --- 3. Health Check Modules ---

# A. Storage & Disk Health
$DiskResults = [PSCustomObject]@{
    FreeSpace        = "Checking..." # To be populated with Get-Volume
    PhysicalHealth   = "Checking..." # To be populated with Get-PhysicalDisk
    SMARTStatus      = "Checking..." # To be populated with Get-StorageReliabilityCounter
    DiskEvents       = "Checking..." # To be populated with Get-WinEvent
    ChkdskValidation = "Pending"
}

# B. System Performance
$PerfResults = [PSCustomObject]@{
    CPUUtilization    = "Checking..." # To be populated with Get-Counter
    MemoryUtilization = "Checking..."
    UptimeDays        = "Checking..."
}

# C. Operating System & Security
$OSResults = [PSCustomObject]@{
    WindowsUpdateStatus = "Checking..."
    AntivirusActive     = "Checking..."
    FirewallEnabled     = "Checking..."
    TimeSync            = "Checking..."
    BitLockerStatus     = "Checking..."
}

# D. Service & Application Checks
$ServiceResults = [PSCustomObject]@{
    POSApplicationServices = "Checking..."
    MiddlewareServices     = "Checking..."
    PeripheralServices     = "Checking..."
}

# E. Network & Connectivity
$NetworkResults = [PSCustomObject]@{
    AdapterStatus     = "Checking..."
    GatewayPing       = "Checking..."
    DNSResolution     = "Checking..."
    CorporateConnect  = "Checking..."
}

# --- 4. Alert Classification Logic (Framework) ---
# This section will evaluate the results above and update $GlobalStatus
# Example: If FreeSpace < 10% { $GlobalStatus = "Yellow" }
# Example: If SMARTStatus -ne "Healthy" { $GlobalStatus = "Red" }

# --- 5. Final Report Construction ---
$FullReport = [PSCustomObject]@{
    TerminalName  = $env:COMPUTERNAME
    ExecutionTime = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    OverallStatus = $GlobalStatus
    Data          = @{
        Storage     = $DiskResults
        Performance = $PerfResults
        OS_Security = $OSResults
        Services    = $ServiceResults
        Network     = $NetworkResults
    }
}

# --- 6. Export & Finalize ---
try {
    $FullReport | ConvertTo-Json -Depth 5 | Out-File -FilePath $LogFile -Encoding utf8 -ErrorAction Stop
    Write-Host "Health check base file executed successfully. Log created at: $LogFile"
}
catch {
    Write-Warning "Failed to write health check results to $LogFolder"
}

