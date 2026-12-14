# Network Testing Instructions

This guide covers running **daskAL** on your local network so you can open it from another device (phone, tablet, or laptop) on the same Wi-Fi/LAN.

## Prerequisites

- Both devices are on the same local network.
- You know your host machine's local IP address (on macOS: **System Settings > Network > Wi-Fi > Details > IP Address**).
- On a fresh clone, you have generated the initial EF Core migration (`dotnet tool restore`, then `dotnet ef migrations add InitialCreate` inside `SchoolManagementSystem.Web/SchoolManagementSystem.Web`).
- `appsettings.json` restricts `AllowedHosts` to `localhost`. You must override `AllowedHosts` (for example `AllowedHosts="*"`) when connecting over a LAN IP, or ASP.NET Core returns HTTP `400 Bad Request`.

## Option 1: Docker

Run from the repository root (where `Dockerfile` and `docker-compose.yml` live).

### Quick container run (plain HTTP on LAN)

```bash
docker build -t school-system .
docker run --rm -p 5093:8080 \
  -e ASPNETCORE_ENVIRONMENT=Development \
  -e AllowedHosts="*" \
  school-system
```

Open `http://<YOUR_IP>:5093` on the other device.

`ASPNETCORE_ENVIRONMENT=Development` is required for plain HTTP because `Production` sets `CookieSecurePolicy.Always` on auth cookies, which prevents signing in without HTTPS. Data inside the container is discarded when the container stops unless you mount a volume at `/app/db` (as `docker-compose.yml` does with `sqldata:/app/db`).

To use `docker-compose.yml` on a plain HTTP LAN instead, override `ASPNETCORE_ENVIRONMENT=Development` and `AllowedHosts="*"` in your compose environment and open `http://<YOUR_IP>:8080`.

### Debugging Docker

```bash
docker ps -a
docker logs <CONTAINER_ID>
```

## Option 2: Local `dotnet run` Script

From the repository root:

```bash
AllowedHosts="*" ./run-network.sh
```

The script binds `http://0.0.0.0:5093` and uses the SQLite database at `SchoolManagementSystem.Web/SchoolManagementSystem.Web/school.db`. Open `http://<YOUR_IP>:5093` on the other device.

## Troubleshooting

- **HTTP 400 Bad Request**: `AllowedHosts` is still set to `localhost`. Pass `AllowedHosts="*"` (or your host IP) as shown above.
- **Sign-in loops or session drops over HTTP**: Confirm `ASPNETCORE_ENVIRONMENT=Development` is set when not serving over HTTPS.
- **Connection timed out**: Check your OS firewall (on macOS, **System Settings > Network > Firewall**) and allow incoming connections to `dotnet` or Docker.
