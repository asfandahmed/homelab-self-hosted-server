# Homelab DNS Infrastructure

A self-hosted DNS infrastructure stack featuring Pi-hole for ad-blocking, Unbound as a recursive DNS resolver with DNSSEC validation, Nginx Proxy Manager for reverse proxy management, and Glance as a dashboard.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        dns_net (172.23.0.0/24)                  │
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐  │
│  │   Glance    │    │   Pi-hole   │    │      Unbound        │  │
│  │ 172.23.0.5  │───▶│ 172.23.0.3  │───▶│    172.23.0.4       │  │
│  │  :8080      │    │  :53, :8081 │    │      :5053          │  │
│  └─────────────┘    └─────────────┘    └─────────────────────┘  │
│                            │                     │              │
│                            ▼                     ▼              │
│                      Ad Blocking           DNSSEC Validation    │
│                      DNS Caching           Recursive Resolution │
└─────────────────────────────────────────────────────────────────┘
                             │
┌────────────────────────────┼────────────────────────────────────┐
│                            ▼                                    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    Nginx Proxy Manager                   │    │
│  │                    :80, :81, :443                        │    │
│  └─────────────────────────────────────────────────────────┘    │
│                        proxy (external)                         │
└─────────────────────────────────────────────────────────────────┘
```

## Services

| Service | Container | IP Address | Ports | Purpose |
|---------|-----------|------------|-------|---------|
| **Pi-hole** | `pihole` | 172.23.0.3 | 53 (DNS), 8081 (Web UI) | Network-wide ad blocking and DNS server |
| **Unbound** | `unbound` | 172.23.0.4 | 5053 | Recursive DNS resolver with DNSSEC |
| **Glance** | `glance` | 172.23.0.5 | 8080 | Dashboard for monitoring services |
| **Nginx Proxy Manager** | `proxy` | - | 80, 81, 443 | Reverse proxy with SSL management |

## Prerequisites

- Docker Engine 20.10+
- Docker Compose v2.0+
- Git

## Directory Structure

```
.
├── docker-compose.yml
├── proxy/
│   ├── Dockerfile
│   ├── data/
│   └── letsencrypt/
├── glance/
│   ├── Dockerfile
│   └── config/
├── pihole/
│   ├── Dockerfile
│   ├── etc-pihole/
│   ├── etc-dnsmasq.d/
│   └── resolv.conf
└── unbound/
    ├── Dockerfile
    ├── etc-unbound/
    │   ├── unbound.conf
    │   ├── a-records.conf
    │   ├── srv-records.conf
    │   ├── forward-records.conf
    │   └── var/
    │       └── root.key
    └── named.root
```

## Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```

2. **Create the external proxy network** (if not already created)
   ```bash
   docker network create proxy
   ```

3. **Configure Pi-hole**
   
   Create the Pi-hole configuration directory and set your web password:
   ```bash
   mkdir -p pihole/etc-pihole pihole/etc-dnsmasq.d
   ```
   
   Configure Pi-hole to use Unbound as its upstream DNS by setting the upstream DNS server to `172.23.0.4#53` in the Pi-hole web interface after initial setup.

4. **Configure Unbound**
   
   Download the root hints file:
   ```bash
   mkdir -p unbound/etc-unbound
   curl -o unbound/named.root https://www.internic.net/domain/named.root
   ```

5. **Start the stack**
   ```bash
   docker compose up -d
   ```

6. **Verify services are running**
   ```bash
   docker compose ps
   ```

## Configuration

### Pi-hole

Access the Pi-hole admin interface at `http://<host-ip>:8081/admin`.

Key configuration steps:
- Set upstream DNS to Unbound: `172.23.0.4#53`
- Enable DNSSEC validation (Unbound handles this)
- Configure your blocklists as needed

### Unbound

The Unbound configuration is located at `./unbound/etc-unbound/unbound.conf`. This setup is optimised for a Raspberry Pi running as a recursive DNS resolver with DNSSEC validation.

#### Configuration Highlights

| Category | Key Settings | Purpose |
|----------|--------------|---------|
| **DNSSEC** | `auto-trust-anchor-file`, `harden-dnssec-stripped`, `val-clean-additional` | Full DNSSEC validation with RFC 5011 trust anchor management |
| **Privacy** | `qname-minimisation`, `aggressive-nsec`, `hide-identity`, `hide-version` | Minimise data sent to authoritative servers |
| **Performance** | `prefetch`, `prefetch-key`, `serve-expired`, `so-reuseport` | Optimised for low-latency responses |
| **Caching** | `msg-cache-size: ~660MB`, `rrset-cache-size: ~1.3GB`, `cache-min-ttl: 300` | Aggressive caching tuned for available RAM |
| **Security** | `harden-glue`, `harden-algo-downgrade`, `harden-below-nxdomain`, `deny-any` | Hardened against various DNS attacks |

#### Key Configuration Values

```yaml
server:
    # Network - listens on port 5053 internally, mapped to 53 externally
    interface: 0.0.0.0@5053
    port: 53
    
    # Caching - tuned for Raspberry Pi memory
    cache-max-ttl: 86400          # 24 hours max cache
    cache-min-ttl: 300            # 5 minutes min cache
    msg-cache-size: 691391146     # ~660MB message cache
    rrset-cache-size: 1382782293  # ~1.3GB RRset cache (2x msg cache)
    neg-cache-size: 8M            # Negative cache for NXDOMAIN
    key-cache-size: 100M          # DNSSEC key cache
    
    # DNSSEC Validation
    auto-trust-anchor-file: "var/root.key"
    root-hints: "root.hints"
    harden-dnssec-stripped: yes
    harden-algo-downgrade: yes
    val-log-level: 1
    val-bogus-ttl: 60
    
    # Privacy
    qname-minimisation: yes       # RFC 7816 - send minimal info upstream
    aggressive-nsec: yes          # RFC 8198 - synthesize NXDOMAIN from NSEC
    hide-identity: yes
    hide-version: yes
    
    # Performance - tuned for multi-core
    num-threads: 3
    num-queries-per-thread: 4096
    outgoing-range: 8192
    prefetch: yes
    prefetch-key: yes
    serve-expired: yes            # Serve stale cache while refreshing
    serve-expired-ttl: 86400
    serve-expired-client-timeout: 1800
    so-reuseport: yes
    
    # Security Hardening
    harden-glue: yes
    harden-below-nxdomain: yes
    harden-large-queries: yes
    harden-short-bufsize: yes
    deny-any: yes
    ratelimit: 1000
    unwanted-reply-threshold: 10000
    
    # Access Control - local networks only
    access-control: 127.0.0.1/32 allow
    access-control: 192.168.0.0/16 allow
    access-control: 172.16.0.0/12 allow
    access-control: 10.0.0.0/8 allow
    
    # Private addresses - prevent DNS rebinding attacks
    private-address: 10.0.0.0/8
    private-address: 172.16.0.0/12
    private-address: 192.168.0.0/16
    private-address: 169.254.0.0/16
    private-address: fd00::/8
    private-address: fe80::/10
    
    # Local zone includes
    include: /opt/unbound/etc/unbound/a-records.conf
    include: /opt/unbound/etc/unbound/srv-records.conf
    include: /opt/unbound/etc/unbound/forward-records.conf

remote-control:
    control-enable: no
```

#### Additional Configuration Files

The Unbound setup uses modular configuration files:

| File | Purpose |
|------|---------|
| `a-records.conf` | Local A record overrides for internal services |
| `srv-records.conf` | SRV records for service discovery |
| `forward-records.conf` | Conditional forwarding rules |
| `root.hints` | Root DNS server hints (update periodically) |
| `var/root.key` | DNSSEC trust anchor (auto-managed via RFC 5011) |


### Glance

Configure Glance by editing `./glance/config/glance.yml`. Refer to the [Glance documentation](https://github.com/glanceapp/glance) for configuration options.

### Nginx Proxy Manager

Access the admin interface at `http://<host-ip>:81`.

Default credentials:
- Email: `admin@example.com`
- Password: `changeme`

## Usage

### Common Commands

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# View logs
docker compose logs -f

# View logs for a specific service
docker compose logs -f pihole

# Restart a specific service
docker compose restart pihole

# Rebuild and restart services
docker compose up -d --build

# Check service status
docker compose ps
```

### Testing DNS Resolution

```bash
# Test Pi-hole DNS
dig @172.23.0.3 google.com

# Test Unbound directly
dig @localhost -p 5053 google.com

# Test DNSSEC validation
dig @172.23.0.3 dnssec-failed.org  # Should fail
dig @172.23.0.3 cloudflare.com +dnssec  # Should return RRSIG records
```

### Updating Root Hints

The root hints file should be updated periodically (every 6 months or so):

```bash
curl -o unbound/named.root https://www.internic.net/domain/named.root
docker compose restart unbound
```

## Network Configuration

### DNS Network (dns_net)

A dedicated bridge network for DNS services with static IP assignments:
- Subnet: `172.23.0.0/24`
- Pi-hole: `172.23.0.3`
- Unbound: `172.23.0.4`
- Glance: `172.23.0.5`

### Proxy Network

An external network for services that need reverse proxy access. Create it manually before starting the stack:

```bash
docker network create proxy
```

## Client Configuration

To use this DNS infrastructure, configure your devices or router to use the host machine's IP address as the DNS server.

### Single Device

Set your device's DNS server to `<host-ip>`.

### Network-wide (Router)

Configure your router's DHCP settings to distribute `<host-ip>` as the DNS server to all clients.

## Troubleshooting

### Pi-hole not resolving queries

1. Verify Unbound is running: `docker compose ps unbound`
2. Test Unbound directly: `dig @172.23.0.4 google.com`
3. Check Pi-hole upstream settings in the web UI
4. Review logs: `docker compose logs pihole`

### DNSSEC validation failures

1. Ensure `named.root` (root hints) is up to date
2. Check Unbound logs: `docker compose logs unbound`
3. Verify the trust anchor: check for `root.key` in the Unbound config directory

### Container connectivity issues

1. Verify the dns_net network exists: `docker network ls`
2. Inspect network: `docker network inspect dns_net`
3. Check container IPs: `docker inspect <container_name> | grep IPAddress`

## Maintenance

### Backup

Important directories to back up:
- `./pihole/etc-pihole/` - Pi-hole configuration and databases
- `./unbound/etc-unbound/` - Unbound configuration (includes `unbound.conf`, `a-records.conf`, `srv-records.conf`, `forward-records.conf`)
- `./unbound/etc-unbound/var/` - DNSSEC trust anchor (`root.key`)
- `./proxy/data/` - Nginx Proxy Manager configuration
- `./proxy/letsencrypt/` - SSL certificates
- `./glance/config/` - Glance dashboard configuration

### Updates

```bash
# Pull latest base images and rebuild
docker compose build --pull
docker compose up -d
```

## Security Considerations

- Change the default Nginx Proxy Manager credentials immediately after first login
- Consider restricting Pi-hole admin access to local network only
- Regularly update container images for security patches
- The `NET_ADMIN` capability is required only if using Pi-hole as a DHCP server

## License

This project is provided as-is for personal/homelab use.

## Acknowledgments

- [Pi-hole](https://pi-hole.net/) - Network-wide ad blocking
- [Unbound](https://nlnetlabs.nl/projects/unbound/about/) - Validating, recursive, caching DNS resolver
- [Nginx Proxy Manager](https://nginxproxymanager.com/) - Easy reverse proxy management
- [Glance](https://github.com/glanceapp/glance) - Self-hosted dashboard