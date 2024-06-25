This page is devoted to troubleshooting Spotify Connect Zeroconf API issues.  There are so many different Spotify Connect manufacturers out there that support the Zeroconf API; some of them do it well, while others leave much to be desired.  Regardless of my opinion, let's dive right into it!

I'm a Windows OS kind of guy, so all OS command-line examples in this document are being ran on a Windows 11 (ESXi VM) machine.

This page is fairly lengthy, so use the following index to get to where you want to be:
* [Discovering Devices on the Local Network]()
  * [DNS-SD Service Discovery Tool](#dns-sd-service-discovery-tool)
  * [DNS-SD Service Browse](#dns-sd-service-browse)
  * [DNS-SD Service Lookup](#dns-sd-service-lookup)
* [Manufacturer Device Zeroconf Reference](#manufacturer-device-zeroconf-reference)

# Discovering Devices on the Local Network

The DNS Service Discovery (DNS-SD) protocol identifies and discovers devices on the network that are enabled with the zero configuration standard.  DNS-SD uses multicast DNS (mDNS). mDNS sends packets to every node on the network to resolve duplicate host names and to query the network for services.

As stated in the [Spotify Zeroconf API](https://developer.spotify.com/documentation/commercial-hardware/implementation/guides/zeroconf) guide:  
_The hardware device must use mDNS/DNS-SD in a way compatible with Apple's Bonjour, to advertise its IP address, the port of its HTTP service, and the path to the ZeroConf API implementation on the web server._

To do this, the manufacturer's device (Speaker, TV, AVR, etc) must register and advertise its service(s) with a service type of `_spotify-connect._tcp.`.  This will indicate to any interested party that the device supports the Spotify Connect Zeroconf protocol.

## DNS-SD Service Discovery Tool

From a Windows command line, you can use the `dns-sd` command to browse for services that are being broadcast on the local network by mDNSResponder (a Bonjour system service that uses Multicast DNS Service Discovery for discovery of services on the local network).

The following topics explain the details of how to use this tool to discover and retrieve Spotify Connect devices.

## DNS-SD Service Browse

So let's explore what Spotify Connect devices can be discovered on our network.  

To do this, we will issue a DNS-SD command to browse for all services that support the Spotify Connect Zeroconf API.  

Issue the following command (from an MS-DOS prompt) to browse for Spotify Connect device instance names are available on the local network:  

`dns-sd -B _spotify-connect._tcp. local.`

#### Command Output: DNS-SD Service Browse
```
C:\Users\thluc>dns-sd -B _spotify-connect._tcp. local.
Browsing for _spotify-connect._tcp..local.
Timestamp     A/R Flags if Domain                    Service Type              Instance Name
13:54:33.369  Add     3  5 local.                    _spotify-connect._tcp.    Bose-ST300
13:54:33.369  Add     3  5 local.                    _spotify-connect._tcp.    Bose-ST10-1 + Bose-ST10-2 (L+R)
13:54:33.369  Add     3  5 local.                    _spotify-connect._tcp.    Bose-ST10-2
13:54:33.369  Add     2  5 local.                    _spotify-connect._tcp.    Bose-ST10-1
13:54:33.417  Add     2  5 local.                    _spotify-connect._tcp.    HAVM-SpotifyConnect
```

Per the command output, I have five different Spotify Connect device instance names on my network:
- Bose-ST300
- Bose-ST10-1 + Bose-ST10-2 (L+R)
- Bose-ST10-2
- Bose-ST10-1
- HAVM-SpotifyConnect


## DNS-SD Service Lookup

Now that we have a list of device instance names, we can query each device for its specific details.  These details include the IP Alias of where the device can be reached on the network, the IP Port number that the device is listening on for Zeroconf API requests, as well as the CPath value that points to the ZeroConf implementation on the server.

Issue the following command (from an MS-DOS prompt) to display the device instance details for instance name `Bose-ST10-1`:

`dns-sd -L "Bose-ST10-1" _spotify-connect._tcp local.`

#### Command Output: DNS-SD Service Lookup
```
C:\Users\thluc>dns-sd -L "Bose-ST10-1" _spotify-connect._tcp local.
Lookup Bose-ST10-1._spotify-connect._tcp.local.
14:44:38.719  Bose-ST10-1._spotify-connect._tcp.local. can be reached at Bose-SM2-341513fbeeae.local.:8200 (interface 5)
 CPath=/zc VERSION=1.0
```

Per the command output, this device instance has the following attributes:
- Instance Name = `Bose-ST10-1`
- IP Alias = `Bose-SM2-341513fbeeae.local.`
- IP Port = `8200`
- CPath = `/zc`
- VERSION = `1.0`

You can then repeat the `dns-sd -L ...` command for each instance name found in the [listed devices output](#command-output-dns-sd-service-browse).






# Manufacturer Device Zeroconf Reference
The following documents the various manufacturers and their devices that have been proven to work with the Spotify ZeroConf API.  These devices contain functionality that natively supports Spotify Connect as a "headless device".  

#### Manufacturer Device List 
Sorted in alphabetical order by manufacturer.  

| Manufacturer| Model | CPath | Port | Notes   
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Blusound | Powernode 330 | `/spotifyconnect` | 11000 | |
| Bose | SoundTouch (ST-10, ST-300) | `/zc` | 8200 | |
| Home Assistant Addon | SpotifyConnect | `/` | [*1] | |
| Onkyo | TX-NR727 | `/SpotifyConnect` | 8080 | Ensure "Network Standby" setting is enabled.|
| TCL | 7128x | `/zc` | [*1] | |
| Yamaha | R-N402D, RX-V481BL | `/goform/spotifyConfig` | 80 | with MusicCast support
| | | `` | |

[*1] port number is dynamic - use `dns-sd -L` to list details to find port number.  
