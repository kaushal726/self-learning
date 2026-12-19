<div class="release" markdown>

# DevOps

## Push, deployment and rollback

After a push, GitHub shows “Saturday Night 2.0” while customers still see “Saturday Night”. Check which version is running in production and whether the deployment succeeded.

<div class="release-path" markdown>

### Release flow

1. :material-source-branch: **Push** to GitHub
2. :material-test-tube: **Test** changes
3. :material-package-variant-closed: **Build** the JAR
4. :material-rocket-launch-outline: **Deploy** V2

**If tests fail**, stop the release. V1 stays live.

</div>

<div class="release-path" markdown>

### If bookings fail after deployment

1. :material-restore: **Roll back** to V1
2. :material-check-circle-outline: **Verify** bookings
3. :material-magnify: **Investigate** V2

</div>

<div class="revision" markdown>

| Topic | What happens | Quick Revision |
| --- | --- | --- |
| Push | Send commits to GitHub. A push can trigger a release if automation is configured. | Check which version is live. |
| Test | Check expected behavior before release. | Stop if checks fail. |
| Build | Package the application for release. | Maven can produce a JAR. |
| Deploy | Make the new version available to users. | Verify the live change. |
| Rollback | Restore a known working release when a new version breaks bookings. | Restore V1, then check bookings. |

</div>

</div>

<div class="release" markdown>

## Reaching a server over Wi-Fi

A Mac runs Spring Boot on port `8080`. A phone joins the same Wi-Fi network. Which address should the phone use?

A home router usually assigns each device a private IP address using DHCP. In this example, the Mac gets `192.168.1.8`. The address can change when the Mac joins another network.

Every device also has its own loopback address, `127.0.0.1`. A request to that address stays on the device that sent it, even when Wi-Fi is off.

<div class="phone-routes" markdown>

- :material-cellphone: **Phone** `127.0.0.1:8080` :material-arrow-right: :material-cellphone: **Same phone**
- :material-cellphone: **Phone** `192.168.1.8:8080` :material-arrow-right: :material-laptop: **Mac via Wi‑Fi**

</div>

For the phone to reach the app, the app must accept connections on the Mac's Wi-Fi address. The network and firewall must also allow them.

### Check both addresses on macOS

<div class="address-checks" markdown>

`ipconfig getifaddr en0`

Shows the local IPv4 address if Wi-Fi uses `en0`.

`ifconfig lo0`

Look for `inet 127.0.0.1` for IPv4 loopback and `inet6 ::1` for IPv6.

</div>

<div class="revision" markdown>

| Phone address | Destination | Quick Revision |
| --- | --- | --- |
| `localhost:8080` | The phone itself | Localhost always means this device. |
| `127.0.0.1:8080` | The phone itself over IPv4 | The request never reaches the router. |
| `192.168.1.8:8080` | The Mac in this example | Use the Mac's current Wi-Fi IP and the application's port. |

</div>

</div>
