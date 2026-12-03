# Research proposal for web app and robot communication

**Research only.** This document explores a proposed connection between the web app and the robot's Raspberry Pi. The proposal still needs implementation and testing.

The web app sends a destination such as room B302. The Raspberry Pi handles ROS and navigation locally and reports the robot's progress. The web app manages the delivery record. The two components communicate through a small REST API.

## 1. Goal

The web app currently simulates a delivery by marking it as arrived after five seconds. The proposed integration would send the destination to the robot and display the actual delivery status.

```text
Web app -- "Go to B302" --> Raspberry Pi -- ROS --> Robot
Web app <-- "En route / Arrived" -- Raspberry Pi
```

## 2. Existing components

- The FastAPI web app runs in Docker. Its `leveringen` table has a `status` enum with the values `aangevraagd` (requested), `onderweg` (en route), `aangekomen` (arrived), `geannuleerd` (cancelled), and `fout` (error).
- The web app already provides `GET /leveringen/{id}` for retrieving a delivery and its status.
- Tailscale is installed on the Raspberry Pis. Example devices are `robot1` at `10.10.216.115` and `robot2` at `10.10.235.148`.

## 3. Network

The web app runs on an online VM, and the robot's Raspberry Pi is on the lab network. The proposal places both devices on the same private Tailscale network so they can reach each other by hostname.

- Add the VM to the same Tailscale network as the Raspberry Pis.
- Use Tailscale hostnames such as `robot1.<tailscale>` for API calls. The same setup can be used whether the VM is hosted remotely or locally.
- If a direct peer-to-peer connection is unavailable, Tailscale can relay the traffic. Check connectivity and latency during testing.

## 4. Proposed API

The web app and Raspberry Pi would exchange REST requests over HTTPS.

### Send a delivery command from the web app to the Raspberry Pi

The web app sends the delivery ID and destination to the Raspberry Pi using its Tailscale hostname.

```text
POST https://robot1.<tailscale>:8000/opdracht
{ "levering_id": 12, "bestemming": "B302" }
```

The Raspberry Pi passes the destination to its local ROS navigation logic.

### Report the delivery status from the Raspberry Pi to the web app

The Raspberry Pi sends a status update when the robot starts moving, arrives, or encounters an error.

```text
PUT https://<vm>.<tailscale>/leveringen/12/status
{ "status": "onderweg" }
```

The web app updates the delivery record, and the frontend retrieves the current status.

## 5. Push or polling

- **Push (proposed).** The web app sends `POST /opdracht` as soon as it saves a delivery request.
- **Polling.** The Raspberry Pi checks the web app for new deliveries every few seconds. A new request may wait until the next check.

If the Raspberry Pi is temporarily unreachable, the delivery stays at `aangevraagd` so the web app can retry later. The Raspberry Pi reports status changes through `PUT /leveringen/{id}/status`.

## 6. Delivery status flow

| Step | Actor | Action | Stored status |
| --- | --- | --- | --- |
| 1 | Staff member | Requests a delivery in the web app | `aangevraagd` |
| 2 | Web app | Saves the delivery and sends `POST /opdracht` to the Raspberry Pi | `aangevraagd` |
| 3 | Raspberry Pi | Starts navigation and reports that the robot is en route | `onderweg` |
| 4 | Raspberry Pi | Reports that the robot has arrived | `aangekomen` |
| 4b | Raspberry Pi | Reports an error or timeout | `fout` |

The web app records the initial request. The Raspberry Pi reports subsequent delivery status changes, which the frontend displays.

## 7. Machine-to-machine authentication

The existing Authentik/OIDC login handles users signing in through a browser. For status updates from the Raspberry Pi, the proposal uses a dedicated API key.

- Store the API key on the Raspberry Pi, for example in an `.env` file.
- Include the key in requests to the web app using the header `X-API-Key: <key>`.
- Require a valid key on the status endpoint.
- Send status updates over HTTPS to the VM's private Tailscale hostname. The VM can use a reverse proxy with a TLS certificate.

## 8. Proposed web app changes

1. Add `PUT /leveringen/{id}/status` and require a valid API key.
2. After `POST /leveringen` saves a delivery, send `POST /opdracht` to the Raspberry Pi with `levering_id` and `bestemming`.
3. Replace the five-second frontend simulation with the status retrieved from the web app.

## 9. Open questions

- Will the web app use one robot or both? If it uses both, how will it select the right Raspberry Pi for each delivery?
- When should the Raspberry Pi report `aangekomen`? Is reaching the waypoint enough, or does the robot need to perform another step?
- Should machine-to-machine authentication use an API key or Authentik client credentials?

## 10. Summary

The proposed integration uses HTTPS over Tailscale. The web app pushes delivery commands to the Raspberry Pi, which handles navigation with ROS and sends status updates back. The proposed status endpoint requires an API key.
