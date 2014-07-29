Interface description of the controller (backend) component used by UE, LocationService and GUI.

* Remark 1: This page contains some early ideas for the controller interface. It is far from being complete or fixed. Feel free to edit this page and add own ideas.
* Remark 2: The interfaces for the decision plugin and for the power management of the access points are not part of this page.

***

The controller component offers a RESTful interface which is available over the internet and over the local network.

This interface can be used by four other components:

* **UE --> Controller:** UE registers itself and updates its context (status) e.g. display on/off or stream on/off.
* **Location Service --> Controller:** The 3rd party location service can inject location information of registered UE.
* **GUI <-- Controller:** The GUI can use this interface to pull the current system state e.g. the context of the UEs or the status of the access points.
* **Controller --> Network Manager:** The Controller can interact with the data network infrastructure (e.g. access points) by making requests to the Network Manager.


## User Equipment

### Endpoints
<table>
<tr>
<th>Endpoint</th>
<th>Method</th>
<th>Description</th>
</tr>

<tr>
<td><code>/api/ue</code></td>
<td>POST</td>
<td>Registers user equipment in the system. Creates context of UE which can later be updated by a PUT request. Returns an URL (with ID) to access the context of this UE.</td>
</tr>

<tr>
<td><code>/api/ue</code></td>
<td>GET</td>
<td>Returns a list of URLs for all currently registered UE.</td>
</tr>

<tr>
<td><code>/api/ue/{id}</code></td>
<td>GET</td>
<td>Returns the complete context (status) of the UE specified by the ID argument.</td>
</tr>

<tr>
<td><code>/api/ue/{id}</code></td>
<td>PUT</td>
<td>Updates the context of a already registered UE.</td>
</tr>

<tr>
<td><code>/api/ue/{id}</code></td>
<td>DELETE</td>
<td>Removes a UE from the system and deletes its context.</td>
</tr>
</table>


### Messages

#### POST <code>/api/ue</code> and PUT <code>/api/ue/{id}</code>
* Request:
```json
{
    "device_id": "device-identifier-1",
    "location_service_id": "node1",
    "position_x": 0,
    "position_y": 0,
    "display_state": 0,
    "active_application": "com.android.browser",
    "wifi_mac": "00:8a:32:ce:fd:7e"
}
```
TODO: Extend this: How is ongoing data transmission (e.g. video stream) on UE described? Receiving yes/no? Bytes/s?
* Response (POST):
```json
[
"/api/ue/9d7034c5008b11e4b714c8bcc8a0a80d"
]
```
* Response (PUT): No data (HTTP Status: 204)

#### GET <code>/api/ue</code>
* Response:
```json
[
"/api/ue/9d7034c5008b11e4b714c8bcc8a0a80d",
"/api/ue/5e8e61d100fd11e4bfafc8bcc8a0a80d",
"/api/ue/57ae409e00fd11e4a3dec8bcc8a0a80d"
]
```

#### GET <code>/api/ue/{id}</code>
* Response:
```json
{
    "display_state": 0,
    "uuid": "ff0616e10b4711e4a2adc8bcc8a0a80d",
    "registered_at": "Mon, 14 Jul 2014 13:14:17 -0000",
    "uri": "/api/ue/ff0616e10b4711e4a2adc8bcc8a0a80d",
    "updated_at": "Mon, 14 Jul 2014 13:14:17 -0000",
    "active_application": "com.android.browser",
    "assigned_accesspoint": "/api/accesspoint/fe36d68c0b4711e49019c8bcc8a0a80d",
    "position_x": 0.0,
    "position_y": 0.0,
    "location_service_id": "node1",
    "device_id": "device-1",
    "wifi_mac": "00:8a:32:ce:fd:7e"
}
```
TODO: Extend this...


## 3rd Party Location Service
We will use a 3rd party location service in the demo. So the location of a UE is not transmitted within context updates done by the UE. To make the integration of the location service easier an additional endpoint for location updates is provided. Each update contains an identifier, which is used to map locations to UEs. This endpoint can also be used to set the location of an access point.

<table>
<tr>
<th>Endpoint</th>
<th>Method</th>
<th>Description</th>
</tr>

<tr>
<td><code>/api/location</code></td>
<td>POST</td>
<td>Delivers new location data. The location is mapped to the UE which has the same location identifier. Attention: The new location is internally only assigned to the UE after an following UE update (PUT). Not directly when this location endpoint is triggered.</td>
</tr>
</table>

### Messages
#### POST <code>/api/location</code>
* Request:
```json
{
    "location_service_id": "node1",
    "position_x": 0,
    "position_y": 0
}
```
* Response: No data (HTTP Status: 204)

## Access Point Status
This interface also provides the current status of the access points which can be used for the demonstration GUI.

<table>
<tr>
<th>Endpoint</th>
<th>Method</th>
<th>Description</th>
</tr>

<tr>
<td><code>/api/accesspoint</code></td>
<td>GET</td>
<td>Returns a list (URLs) of attached access points.</td>
</tr>

<tr>
<td><code>/api/accesspoint/{id}</code></td>
<td>GET</td>
<td>Returns the current status of an access point.</td>
</tr>
</table>

### Messages
#### GET <code>/api/accesspoint</code>
* Response:
```json
[
"/api/accesspoint/9d7034c5008b11e4b714c8bcc8a0a80d",
"/api/accesspoint/5e8e61d100fd11e4bfafc8bcc8a0a80d",
"/api/accesspoint/57ae409e00fd11e4a3dec8bcc8a0a80d"
]
```

#### GET <code>/api/accesspoint/{id}</code>
* Response:
```json
{
    "uuid": "fe36d68c0b4711e49019c8bcc8a0a80d",
    "uri": "/api/accesspoint/fe36d68c0b4711e49019c8bcc8a0a80d",
    "registered_at": "Mon, 14 Jul 2014 13:14:16 -0000",
    "position_x": 100.0,
    "position_y": 100.0,
    "location_service_id": "loc_ap1",
    "assigned_ue_list": [
        "/api/ue/fee4203a0b4711e4af87c8bcc8a0a80d",
        "/api/ue/fee74f4f0b4711e49673c8bcc8a0a80d",
        "/api/ue/fee8f42b0b4711e4adb8c8bcc8a0a80d"
    ],
    "power_state": "radio_on",
    "device_id": "AP1",
    "ssid": "WLAN1"
}
```
(for available power states see below)

## Network manager
This interface provides access to the network infrastructure so that controller can issue real-time configuration commands to the access points.

<table>
<tr>
<th>Endpoint</th>
<th>Method</th>
<th>Description</th>
</tr>

<tr>
<td><code>/api/network/{mac}</code></td>
<td>POST</td>
<td>Changes the enabled access points for the specified MAC address.</td>
</tr>

<tr>
<td><code>/api/network/accesspoint</code></td>
<td>GET</td>
<td>Retrieves the access points list, grouped by usage availability.</td>
</tr>


<tr>
<td><code>/api/network/accesspoint/{uuid}/power_state</code></td>
<td>GET</td>
<td>Retrieves the access point power state.</td>
</tr>


<tr>
<td><code>/api/network/accesspoint/{uuid}/power_state/{state}</code></td>
<td>PUT</td>
<td>Set the access point power state.</td>
</tr>

</table>

### Messages
#### POST <code>/api/network/client/{mac}</code>
* Request:
```json
{
    "enable_on": [
        "9d7034c5008b11e4b714c8bcc8a0a80d",
        "393464c5008b11e4b714c8bcc8a92637"
    ],
    "disable_on": [
        "1d7034c5008b11e4b714c8bcc8a0a803",
        "a93464c5008b11e4b714c8bcc8a92632"
    ]
}
```
* Response (POST): No data (HTTP Status: 204)

#### GET <code>/api/network/accesspoint</code>
* Response:
```json
{
    "online": [
        "9d7034c5008b11e4b714c8bcc8a0a80d",
        "5e8e61d100fd11e4bfafc8bcc8a0a80d",
        "57ae409e00fd11e4a3dec8bcc8a0a80d"
    ],
    "offline": [
        "9d7034c5008b11e4b714c8bcc8a0a81d",
        "5e8e61d100fd11e4bfafc8bcc8a0a81d",
        "57ae409e00fd11e4a3dec8bcc8a0a81d"	
    ]
}
```
* "Offline" access points are the ones not available for usage since can't be controlled by the Network Manager (i.e. not powered, not reachable, out of order, etc.)

#### GET <code>/api/network/accesspoint/{uuid}/power_state</code>
* Response:
```json
{
    "power_state": "radio_on"
}
```
* Planned power states: "radio_on", "radio_off"

#### PUT <code>/api/network/accesspoint/{uuid}/power_state/{state}</code>
* Response (PUT): No data (HTTP Status: 204)
