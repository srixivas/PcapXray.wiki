# Traffic/Filter Image
* Each image visualized through PcapXray is also saved as a `png` file in the Report directory. 
* Image name having the type of traffic and filter settings ==> 
```
<pcap-filename>_<traffic-chosen>_<filter-from>_<filter-to>.png
```

# Packet Details
* Packet details are stored specific to the `STREAM as the key` ==> `FROM-IP/TO-IP/PORT`
* Structure of each stream data has
```
{
FROM-IP/TO-IP/PORT: { # Stream Name
  Ethernet: { # Mac address 
     dst: "...",
     src: "..."
  },
  Payload: { # Payload if present 
     forward: ["...", "...", "..." ],
     reverse: ["...", "...", "..." ]
  }
 }
}
```
  
# Device Details


# Communication Details

