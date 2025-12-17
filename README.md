# Task – Network Traffic Analysis using Wireshark

## Objective
To install Wireshark, capture live network traffic, apply filters, and analyze HTTP and HTTPS communication to understand basic packet-level behavior.

## Tools Used
- Wireshark
- Npcap
- Windows 11
- Web browser (Edge / Chrome)

## Installation Steps
1. Download Wireshark from the official website.
2. Install Wireshark with default options.
3. Install Npcap when prompted:
   - Keep "Restrict Npcap driver's access to Administrators only" checked.
   - Other options left unchecked.
4. Reboot the system after installation.

## Packet Capture Process
1. Open Wireshark after reboot.
2. Select the active network interface (Wi-Fi).
3. Click **Start Capture**.
4. Generate network traffic by browsing websites.

## Traffic Analysis
- Applied display filter: `http`
- Observed that most modern websites use HTTPS (TLS).
- Used http://neverssl.com to demonstrate unencrypted HTTP traffic.
- Verified packets such as TCP, DNS, TLS, and HTTP.

## Observations
- HTTPS traffic is encrypted and shown as TLS packets.
- HTTP traffic is visible in plain text.
- Modern browsers prefer HTTPS by default.
- Wireshark successfully captured live packets.

## Screenshots Included
- Wireshark interface selection
- Live packet capture
- HTTP filter applied
- NeverSSL website (HTTP)

## Conclusion
This task demonstrated how Wireshark can be used to capture and analyze live network traffic. It highlights the importance of HTTPS for secure communication and shows how packet analysis helps understand network behavior.
