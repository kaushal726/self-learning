---
title: DevOps
description: Follow a release from GitHub to production and trace requests between a phone and a Mac.
---

# DevOps

## Table of Contents

**[Releases](#push-deployment-and-rollback)**

1. [Push and deployment](#push-and-deployment)
2. [Tests and builds](#tests-and-builds)
3. [Verification and rollback](#verification-and-rollback)

**[Local networking](#reaching-a-server-over-wi-fi)**

1. [Wi-Fi addresses and DHCP](#wi-fi-addresses-and-dhcp)
2. [Localhost and loopback](#localhost-and-loopback)
3. [Connecting from a phone](#connecting-from-a-phone)
4. [Checking both addresses on macOS](#check-both-addresses-on-macos)

**[Jump to Quick Revision](#quick-revision)**

---

## Push, deployment and rollback

### Push and deployment

You rename an event from **Saturday Night** to **Saturday Night 2.0** and run `git push`. GitHub shows the new name. Customers still see the old one. How can both be correct?

GitHub has the latest commit. The customer gets the event page from the application running in production. A **deployment** puts a new version of that application into service.

A push can start a release automatically if the project has a deployment workflow. Otherwise, someone has to start it. Check which commit is running in production and whether the deployment finished.

### Tests and builds

In a Spring Boot project, `mvn test` runs the tests. For example, a booking test might check that a customer can still reserve a seat after the event name changes.

A **build** turns the source code into a package that can run on a server. For a Maven project configured to produce a JAR, `mvn package` runs the earlier lifecycle steps, including tests by default, and creates the JAR.

Suppose a push to GitHub starts the tests automatically. Version 1 (V1) serves customers while version 2 (V2) is being tested. The result decides what happens next.

```text
Tests after a push
  ├─ Fail → V1 stays live
  └─ Pass → Build JAR → Deploy V2
```

If a test fails, stop the release and investigate the failure. Customers can keep using V1.

### Verification and rollback

After deployment, check the event name and the booking flow. A successful deployment can still leave customers unable to book.

If V2 breaks bookings and V1 is safe to restore, **roll back** to V1. Verify that bookings work again, then investigate what went wrong in V2.

```text
Booking test after rollback
  ├─ Pass → Investigate V2
  └─ Fail → Continue recovery
```

## Reaching a server over Wi-Fi

### Wi-Fi addresses and DHCP

A Mac runs a Spring Boot application on port `8080`. A phone joins the same Wi-Fi network. Which address should the phone use to open the app?

A home router usually uses **DHCP** to assign a private IP address to each device. In this example, the Mac gets `192.168.1.8` and the phone gets `192.168.1.9`. These addresses can change when the devices join another network.

```text
Wi-Fi router
  ├── Mac     192.168.1.8
  └── Phone   192.168.1.9
```

### Localhost and loopback

Every device can talk to itself. The operating system provides a **loopback** interface for this purpose. It works even when Wi-Fi is off.

The name `localhost` usually resolves to the IPv4 loopback address `127.0.0.1` or the IPv6 loopback address `::1`. Both the Mac and phone can use the same loopback address because each request stays on the device that made it.

### Connecting from a phone

Open `http://127.0.0.1:8080` on the phone and it looks for an app on the phone itself. The request never reaches the router.

Open `http://192.168.1.8:8080` instead and the phone tries to reach the Mac. The IP identifies the Mac on this network. The port tells the Mac which service the phone wants.

```text
From the phone
  ├─ 127.0.0.1:8080
  │  └─ Phone itself
  └─ 192.168.1.8:8080
     └─ Wi-Fi → Mac → Spring Boot
```

For the connection to succeed, the app must accept connections on the Mac's Wi-Fi address. The network and firewall must also allow them.

### Check both addresses on macOS

If Wi-Fi uses the `en0` interface, run this command in Terminal to see its current IPv4 address.

```bash
ipconfig getifaddr en0
```

In this example, the result is `192.168.1.8`. Use the address your Mac reports when connecting from another device.

To inspect the Mac's loopback interface, run this command.

```bash
ifconfig lo0
```

Look for these two lines in the output.

```text
inet 127.0.0.1 netmask 0xff000000
inet6 ::1 prefixlen 128
```

The `inet` line shows IPv4 loopback. The `inet6` line with `::1` shows its IPv6 equivalent.

---

## Quick Revision

### Releases

| Topic | Quick Revision |
| --- | --- |
| Push | A push updates GitHub. Production can still be running an older commit. |
| Automation | A push starts a release only when a workflow connects the two. |
| Test | Tests check expected behavior. In this workflow, a failed test keeps V1 live. |
| Build | A build packages the code. For this Spring Boot app, the output is a JAR. |
| Deployment | Deployment makes the new version available to customers. |
| Verification | Seeing the new event name confirms the change. Making a booking checks that the feature still works. |
| Rollback | A rollback restores a working release. Recovery is confirmed when bookings work again. |

### Local networking

| Topic | Quick Revision |
| --- | --- |
| DHCP | A home router usually assigns each device a private IP. The address can change on a new network. |
| Localhost | On a phone, `localhost` points to the phone, even when the Mac shares its Wi-Fi. |
| Loopback | Requests to `127.0.0.1` or `::1` stay on the device. Loopback works without Wi-Fi. |
| IP and port | In `192.168.1.8:8080`, the IP identifies the Mac and the port selects the service. |
| Phone access | The app must listen on the Mac's Wi-Fi address and the network and firewall must allow the connection. |

### macOS commands

| Interface | Quick Revision |
| --- | --- |
| Wi-Fi | `ipconfig getifaddr en0` shows the current IPv4 address when Wi-Fi uses `en0`. |
| Loopback | `ifconfig lo0` shows the Mac's loopback addresses, including `127.0.0.1` and `::1`. |
