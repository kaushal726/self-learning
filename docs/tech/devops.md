# DevOps

## Push, deployment and rollback

After a push, GitHub shows “Saturday Night 2.0” while customers still see “Saturday Night”. Check which version is running in production and whether the deployment succeeded.

```mermaid
flowchart TD
    A[Local change] -->|Push| B[GitHub]
    B -->|Release process| C[Test]
    C -->|Fail| D[Stop the release]
    C -->|Pass| E[Build]
    E -->|Deploy| F[V2 live]
    F -->|Bookings fail| G[Roll back to V1]
    G --> H[Verify bookings]
    H -->|Bookings work again| I[Investigate the V2 failure]
```

| Topic | Simple explanation | Quick Revision |
| --- | --- | --- |
| Push | Send commits to GitHub. A push can trigger a release if automation is configured. | Check which version is live. |
| Test | Check expected behavior before release. | Stop if checks fail. |
| Build | Package the application for release. | Maven can produce a JAR. |
| Deploy | Make the new version available to users. | Verify the live change. |
| Rollback | Restore a known working release when a new version breaks bookings. | Restore V1, then check bookings. |
