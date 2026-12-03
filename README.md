# Multimodal Time Synchronization Using Meinberg NTP

A practical guide to synchronizing multiple computers and physiological data acquisition systems using Meinberg Network Time Protocol (NTP) for virtual reality (VR), human-computer interaction (HCI), and multimodal research.

## 1. Motivation

Multimodal research experiments often involve multiple devices and software applications collecting data simultaneously. These systems may operate on different computers, use different sampling frequencies, and rely on independent clocks.

Even when data collection begins at approximately the same time, differences between system clocks can introduce temporal misalignment. This becomes particularly problematic when analyzing relationships between physiological responses, user interactions, and environmental events.

This repository documents a synchronization approach developed for multimodal VR research using Meinberg NTP.

The objective is to establish a common time reference across data acquisition computers so that recorded signals can be aligned during post-processing.

## 2. Research Applications

This synchronization approach is relevant to experiments involving:

- Virtual reality applications developed using Unity
- Eye-tracking data
- Head position and orientation
- Electrocardiography (ECG)
- Electrodermal activity (EDA/GSR)
- Heart rate measurements
- Continuous subjective feedback
- User interaction and environmental event logging

In our VR research, Meinberg NTP was used alongside physiological data acquisition through Shimmer Consensys.

## 3. System Architecture

The general synchronization architecture is:

```text
        External NTP Time Sources
                   |
                   v
          Central NTP Server
             (Meinberg)
                   |
           Local Area Network
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
    VR/Unity    Consensys    Other Data
      PC           PC       Acquisition PC
       |           |           |
       v           v           v
   Eye/Head     ECG/GSR      Other Data
   User Input
       |           |           |
       +-----------+-----------+
                   |
                   v
       Timestamp-Based Alignment
```

Each participating computer synchronizes its system clock with a common NTP server. Data acquisition applications then record timestamps based on their respective synchronized clocks, provided they support host-system timestamps.

This diagram represents a recommended deployment architecture.

## 4. Requirements

### Hardware

- Two or more data acquisition computers
- Ethernet or Wi-Fi network
- Physiological sensors or other experimental devices

### Software

- Windows 10 or Windows 11
- Meinberg NTP for Windows
- Meinberg NTP Time Server Monitor (optional)
- Administrator access
- Linux NTP client (if applicable)

Download Meinberg NTP from:

https://www.meinbergglobal.com/english/sw/ntp.htm

## 5. Configure the Central NTP Server

### Step 1: Install Meinberg NTP

1. Download the Meinberg NTP installer.
2. Run the installer as administrator.
3. Follow the installation instructions.
4. Configure NTP to run as a Windows service.
5. Locate the NTP configuration file after installation.

A typical installation stores the configuration file at:

```text
C:\Program Files (x86)\NTP\etc\ntp.conf
```

The exact directory may depend on the installation settings.

### Step 2: Configure External Time Sources

Open `ntp.conf` using a text editor with administrator privileges.

Example upstream configuration:

```conf
server 0.pool.ntp.org iburst
server 1.pool.ntp.org iburst
server 2.pool.ntp.org iburst
server 3.pool.ntp.org iburst
```

The `iburst` option helps the client establish initial synchronization more quickly.

Ensure that the server configuration permits time requests from the authorized experimental network. Retain the appropriate access restrictions rather than exposing the NTP service to the public internet.

### Step 3: Restart the NTP Service

Open Command Prompt as administrator.

```cmd
net stop ntp
net start ntp
```

### Step 4: Verify Server Synchronization

Run:

```cmd
ntpq -p
```

This command displays the configured time sources, their connectivity, estimated clock offsets, and other synchronization statistics.

A peer marked with `*` indicates the currently selected synchronization source.

### Step 5: Identify the Server IP Address

Run:

```cmd
ipconfig
```

Locate the IPv4 address corresponding to the network interface used by the experimental computers.

For example:

```text
192.168.1.100
```

This is an illustrative IP address. Replace it with the actual server address.

A stable IP address or DHCP reservation is recommended.

## 6. Configure Client Computers

### Method A: Using Meinberg NTP

Install Meinberg NTP on each participating Windows computer.

Open the client's `ntp.conf` file and configure the central server as its time source:

```conf
server 192.168.1.100 iburst
```

For a common-reference deployment, replace competing upstream server entries with the intended central server.

Restart the NTP service:

```cmd
net stop ntp
net start ntp
```

Verify synchronization:

```cmd
ntpq -p
```

Once synchronization is established, the central NTP server should appear as the selected time source.

### Method B: Using Windows Time Service

Alternatively, computers can use the built-in Windows Time Service to communicate with the central NTP server.

Run Command Prompt as administrator:

```cmd
w32tm /config /manualpeerlist:"192.168.1.100,0x8" /syncfromflags:manual /update
```

Restart the Windows Time Service:

```cmd
net stop w32time
net start w32time
```

Request synchronization:

```cmd
w32tm /resync
```

Verify the synchronization status:

```cmd
w32tm /query /status
```

Check the selected time source:

```cmd
w32tm /query /source
```

The reported source should correspond to the configured NTP server.

Use either Meinberg NTP or Windows Time Service to discipline the system clock. Avoid running competing clock synchronization services simultaneously.

Windows domain policies may restrict changes to the Windows Time Service.

## 7. Synchronizing Linux Computers

For Linux systems running the classic NTP daemon, edit:

```text
/etc/ntp.conf
```

Add the central NTP server:

```conf
server 192.168.1.100 iburst
```

Restart the service:

```bash
sudo systemctl restart ntp
```

Verify synchronization:

```bash
ntpq -p
```

Depending on the Linux distribution, the system may instead use Chrony, NTPsec, or systemd-timesyncd. Configuration paths and service names should be adjusted accordingly.

## 8. Network and Firewall Configuration

NTP communicates using UDP port 123.

Ensure that:

- All acquisition computers can reach the central NTP server.
- UDP port 123 is permitted between the server and authorized clients.
- The central server can communicate with its upstream time sources.
- Network policies do not block NTP traffic.

Do not disable the entire firewall. Configure a restricted rule for the required NTP traffic instead.

A basic network connectivity check can be performed using:

```cmd
ping 192.168.1.100
```

However, a successful ping does not guarantee that NTP traffic is permitted.

## 9. Verify Synchronization Accuracy

Run the following command:

```cmd
ntpq -p
```

The output contains several important fields.

| Field | Description |
|---|---|
| remote | Configured time source |
| refid | Reference identifier |
| st | NTP stratum |
| when | Time since the last response |
| poll | Polling interval |
| reach | Recent communication history |
| delay | Estimated round-trip network delay |
| offset | Estimated clock difference |
| jitter | Variation in measured clock offsets |

Important indicators:

- `*` — Currently selected synchronization source.
- `+` — Acceptable candidate time source.
- `reach = 377` — Responses received for the previous eight polling attempts.
- `offset` — Estimated clock difference in milliseconds.

### Example from an Experimental Setup

The following values were recorded during NTP verification on December 17, 2024.

| Time Source | Status | Reach | Offset (ms) |
|---|---|---:|---:|
| Selected upstream server | Selected | 377 | -0.951 |
| Cloudflare time server | Candidate | 377 | -5.852 |
| MCI time server | Candidate | 377 | -1.306 |

These observations demonstrate successful communication with the upstream time sources and millisecond-scale estimated clock offsets at the time of verification.

These measurements should not be interpreted as guaranteed synchronization accuracy between every acquisition computer or physiological sensor.

## 10. Integration with VR and Physiological Data Collection

### Unity

Unity applications can record UTC timestamps using the system clock:

```csharp
using System;

long timestamp = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();
```

Alternatively, a human-readable timestamp can be recorded:

```csharp
string timestamp = DateTime.UtcNow.ToString("O");
```

Example:

```text
timestamp,event,value
1734440000000,FMS,2.5
1734440000200,FMS,2.6
1734440000400,FMS,2.8
```

The Unix timestamp provides a common reference that can be compared across acquisition computers.

For precise within-session intervals, also consider recording a monotonic elapsed-time value.

### Shimmer Consensys

For physiological data collection using Shimmer Consensys:

1. Synchronize the host computer with the central NTP server.
2. Verify the host computer's synchronization status.
3. Connect and initialize the Shimmer sensors.
4. Configure the required physiological channels.
5. Begin data acquisition.
6. Export the recorded physiological signals.
7. Identify whether the exported timestamps represent host time or sensor-local time.
8. Convert timestamps to a common reference before aligning them with Unity data.

Synchronizing the Consensys host computer does not automatically synchronize the internal hardware clock of every connected sensor.

## 11. Handling Devices with Independent Clocks

Some physiological sensors maintain their own internal timestamps and cannot communicate directly with an NTP server.

In these cases, synchronizing the host computer alone may not be sufficient.

A linear timestamp calibration model can be used:

```text
t_host = a * t_sensor + b
```

Where:

- `t_host` is the calibrated host timestamp.
- `t_sensor` is the original sensor timestamp.
- `a` represents clock drift correction.
- `b` represents the initial clock offset.

Given two reliable synchronization events:

```text
a = (host_end - host_start) /
    (sensor_end - sensor_start)

b = host_start - a * sensor_start
```

Python implementation:

```python
def calibrate_timestamps(
    sensor_timestamps,
    sensor_start,
    sensor_end,
    host_start,
    host_end
):
    a = (
        (host_end - host_start)
        / (sensor_end - sensor_start)
    )

    b = host_start - a * sensor_start

    return a * sensor_timestamps + b
```

This approach can be useful for devices such as Polar H10 when sensor-local timestamps must be mapped to host-system time.

The synchronization events should correspond to the same physical events. Arbitrary recording start and stop times may introduce additional errors.

## 12. Multimodal Data Alignment

Once all timestamps have been converted to a common time reference, signals can be aligned through:

- Timestamp-based merging
- Nearest-neighbor matching
- Temporal interpolation
- Window-based aggregation
- Resampling to a common frequency

Example using Python:

```python
import pandas as pd

vr = pd.read_csv("vr_data.csv")
physiology = pd.read_csv("physiology_data.csv")

vr["timestamp"] = pd.to_datetime(
    vr["timestamp"], unit="ms", utc=True
)

physiology["timestamp"] = pd.to_datetime(
    physiology["timestamp"], unit="ms", utc=True
)

vr = vr.sort_values("timestamp")
physiology = physiology.sort_values("timestamp")

aligned_data = pd.merge_asof(
    vr,
    physiology,
    on="timestamp",
    direction="nearest",
    tolerance=pd.Timedelta("100ms")
)

aligned_data.to_csv(
    "aligned_data.csv",
    index=False
)
```

The matching tolerance should be selected according to the sampling frequencies, measured synchronization uncertainty, and experimental requirements.

## 13. Pre-Experiment Checklist

Before each experimental session:

- [ ] Verify that the central NTP server is running.
- [ ] Verify that the central server has a valid time source.
- [ ] Verify synchronization on all acquisition computers.
- [ ] Confirm the intended NTP server is selected.
- [ ] Inspect clock offsets and jitter.
- [ ] Confirm that timestamps use consistent units and UTC.
- [ ] Check sensor connectivity.
- [ ] Record a short test session.
- [ ] Verify timestamp alignment across exported files.
- [ ] Save synchronization logs for reproducibility.

## 14. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| NTP server not reachable | Network or firewall restrictions | Check network connectivity and UDP port 123 |
| Reach remains zero | No successful NTP responses | Verify server address, service and firewall |
| No peer marked with `*` | Synchronization not established | Inspect peer status and upstream connectivity |
| Incorrect time source | Incorrect configuration | Review the configuration and restart the service |
| Large clock offsets | Clock drift or network delays | Investigate clock stability and network conditions |
| Sensor timestamps do not match | Independent sensor clock | Apply timestamp calibration |
| Different sample counts | Different sampling frequencies | Resample or perform timestamp-based alignment |
| Constant time difference | Time zone or timestamp format mismatch | Convert all timestamps to UTC |

## 15. Limitations

NTP provides synchronization between computer system clocks. It does not necessarily guarantee synchronization between individual sensor measurements.

Additional sources of temporal uncertainty include:

- Bluetooth transmission latency
- USB communication delays
- Sensor buffering
- Software processing delays
- Operating system scheduling
- Unity frame timing
- Independent sensor clocks
- Network latency and asymmetry

For experiments requiring precise event-level synchronization, hardware triggers, shared synchronization events, or other dedicated timing mechanisms may be necessary.

Synchronization accuracy should be evaluated independently for each experimental configuration.

## 16. References

- Meinberg NTP Software: https://www.meinbergglobal.com/english/sw/ntp.htm
- Network Time Protocol: https://www.ntp.org/
- NTP Support Documentation: https://support.ntp.org/
- Windows Time Service Documentation: https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/

## 17. Contributions

Researchers and developers are welcome to contribute improvements, additional device configurations, synchronization validation procedures, and troubleshooting experiences.

The goal of this repository is to make multimodal research data synchronization more accessible and reproducible.

## 18. Acknowledgments

This documentation was motivated by practical synchronization requirements encountered during multimodal virtual reality and physiological signal research at Kennesaw State University.

Meinberg NTP and all referenced third-party software remain the property of their respective developers.
