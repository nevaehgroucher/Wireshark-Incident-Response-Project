# Wireshark: Network Traffic Analysis for Incident Response

Student: Nevaeh Groucher
Course: Cybersecurity Final Project
Tool: Wireshark



## 1. Tool Overview

Wireshark is a free and open-source network protocol analyzer used to capture and examine network traffic. It allows cybersecurity professionals to inspect individual packets and analyze the protocols, addresses, ports, and other information involved in network communications.

Wireshark can be used for network troubleshooting, security monitoring, incident response, and network investigations. During a cybersecurity investigation, Wireshark can help an analyst determine which systems are communicating, what protocols are being used, and whether network activity appears unusual or requires additional investigation.

For this project, Wireshark was used to capture and analyze network traffic from a macOS system. The investigation focused on DNS, HTTP, and TLS traffic.



## 2. Tool Requirements, Setup, and Workflow

### Requirements

The following were used for this project:

* macOS computer
* Wireshark
* Network connection
* Permission to capture network traffic

### Setup

Wireshark was installed on macOS and given the necessary permissions to capture traffic from the Wi-Fi network interface (en0).

A packet capture was started using the Wi-Fi interface. Normal network activity was generated while the capture was running. The capture was then stopped and analyzed using Wireshark's display filters.

### Workflow

1. Open Wireshark.
2. Select the Wi-Fi network interface (en0).
3. Start a packet capture.
4. Generate normal network traffic.
5. Stop the capture.
6. Apply display filters to identify specific protocols.
7. Examine individual packets and protocol details.
8. Interpret the observed traffic.
9. Determine whether the activity requires additional investigation.

### Investigation Workflow

Network Traffic → Packet Capture → Protocol Filtering → Packet Analysis → Findings → Incident Response Decision

---

## 3. Core Features

### Packet Capture

Wireshark can capture network packets as they travel across a network interface. Each packet can then be examined individually.

Packet captures provide information about network communications, including source and destination addresses, protocols, ports, packet length, and other protocol-specific information.

### Display Filters

Display filters allow analysts to focus on specific types of network traffic.

Examples used during this project include:

```text
dns
```

Displays DNS traffic.

```text
http
```

Displays HTTP traffic.

```text
tls
```

Displays TLS traffic.

```text
tcp
```

Displays TCP traffic.

Filters are useful because a packet capture can contain a large amount of information. Filtering allows an analyst to focus on traffic relevant to the investigation.

### Packet Details

Wireshark allows individual packets to be expanded and examined by protocol layer. This can include Ethernet, IP, TCP or UDP, and application-layer information.

### Protocol Analysis

Wireshark supports analysis of many different network protocols. This allows analysts to investigate different types of communication within the same packet capture.



## 4. Practical Application

### Scenario

A security analyst is investigating network activity from a workstation. The analyst wants to determine what types of communications are occurring and whether any activity appears unusual enough to require additional investigation.

### Objective

The objective of the investigation was to:

1. Capture network traffic.
2. Identify DNS activity.
3. Identify HTTP activity.
4. Identify encrypted TLS traffic.
5. Examine individual packets.
6. Determine whether the observed activity appeared suspicious.

### Step 1: Capture Network Traffic

Wireshark was opened and the Wi-Fi interface (en0) was selected. A packet capture was allowed to run while normal network activity occurred.

The capture was then stopped and saved as a .pcapng file for analysis.

### Step 2: Analyze DNS Traffic

The following display filter was used:

```text
dns
```

DNS packets were displayed and individual packets were examined.

One of the observed DNS requests involved:

```text
mesu.apple.com
```
![DNS Traffic](dns-filter.png)
![DNS Traffic](dns-filter.png)
This domain is associated with Apple's software update infrastructure. The observation demonstrates how Wireshark can show which domains a system is attempting to resolve.

### Step 3: Analyze HTTP Traffic

The following filter was used:

```text
http
```

Two HTTP packets were identified in the capture.

One packet contained the host:

```text
ocsp.digicert.com
```

This domain is associated with DigiCert's Online Certificate Status Protocol (OCSP) infrastructure, which is used to check certificate status.

The observation demonstrates that network traffic that initially appears unfamiliar should be investigated before being classified as malicious.
![DNS Traffic](http-digicert.png)

### Step 4: Analyze TLS Traffic

The following filter was used:

```text
tls
```

TLS traffic was identified in the capture.

TLS is commonly used to encrypt network communications. Wireshark can still provide useful information about encrypted connections, even though the contents of encrypted communications are generally not visible without the appropriate decryption information.
![DNS Traffic](tls-traffic.png)

### Findings

The traffic examined during this investigation appeared consistent with legitimate network activity. The DNS request to mesu.apple.com and HTTP communication involving ocsp.digicert.com demonstrate legitimate services that a workstation may communicate with.

The investigation also demonstrated an important incident-response principle: network traffic should not be classified as malicious based solely on the presence of an unfamiliar domain or connection. Analysts should investigate the context and available evidence before making a determination.

### Incident Response Decision

Based on the traffic examined, there was not enough evidence to classify the observed activity as malicious.

In a real incident-response environment, an analyst could continue the investigation by correlating the packet information with other sources such as endpoint detection tools, DNS logs, firewall logs, proxy logs, or SIEM data.

---

## 5. Incident Response Lifecycle

Wireshark is primarily useful during the Detection and Analysis phases of incident response, but its findings can support several other phases.

### Preparation

Network packet captures and Wireshark can help security teams understand normal network behavior and establish network visibility.

### Detection

Wireshark can help analysts identify unusual network communications, protocols, connections, or packet behavior.

### Analysis

This is one of Wireshark's strongest uses. Analysts can inspect individual packets and protocol information to understand what occurred.

### Containment

Information discovered through packet analysis can help identify systems, IP addresses, or communications that may need to be blocked or isolated.

### Eradication and Recovery

Wireshark can help verify whether suspicious communications continue after remediation.

### Lessons Learned

Packet captures can provide evidence that helps security teams understand an incident and improve future monitoring and security controls.



## 6. Strengths and Limitations

### Strengths

* Free and open source
* Detailed packet-level visibility
* Supports a large number of network protocols
* Powerful display filters
* Useful for cybersecurity investigations
* Useful for troubleshooting and network analysis
* Provides detailed protocol information
* Widely used by cybersecurity and networking professionals

### Limitations

* Large packet captures can contain significant amounts of data and become difficult to analyze.
* Wireshark requires networking knowledge to interpret packet information correctly.
* Encrypted traffic limits visibility into the actual contents of communications.
* Packet captures can contain sensitive information.
* Wireshark provides evidence but does not automatically determine whether traffic is malicious.
* Analysts often need to correlate Wireshark findings with other security tools and data sources.



## 7. Key Takeaways

This project demonstrated how Wireshark can be used to capture and analyze network traffic during a cybersecurity investigation.

The investigation showed that Wireshark can:

* Provide detailed visibility into network communications.
* Filter traffic by protocol.
* Examine DNS, HTTP, and TLS activity.
* Help analysts investigate potentially suspicious communications.
* Provide evidence that supports incident-response decisions.

One of the most important lessons from the investigation was that network evidence requires interpretation. A domain or connection that initially appears suspicious may have a legitimate purpose. Security analysts should therefore investigate the context and correlate findings with other sources before determining that activity is malicious.



## 8. References

* Wireshark Foundation. Wireshark Official Website.
* Wireshark Foundation. Wireshark User's Guide.
* Wireshark Foundation. Wireshark Display Filter Reference.
* Course materials and lecture resources.
