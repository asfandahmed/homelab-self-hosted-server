FROM pihole/pihole:latest

# Set timezone
ENV TZ=Australia/Melbourne

# Pi-hole FTL configuration
ENV FTLCONF_webserver_api_password=password \
    FTLCONF_dns_listeningMode=ALL

# DHCP configuration
ENV DCHP_ACTIVE=true \
    DCHP_START=10.0.0.1 \
    DCHP_END=10.0.0.254 \
    DCHP_ROUTER=10.0.0.138 \
    DCHP_LEASETIME=3d

ENV PIHOLE_DNS_=172.23.0.4#5053 \
    DNSSEC=true

# Expose ports
EXPOSE 53/tcp 53/udp 80 443

# Labels for Glance dashboard integration
LABEL glance.name="Pi-hole" \
      glance.icon="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/pi-hole.svg" \
      glance.description="Network-wide ad blocking"
