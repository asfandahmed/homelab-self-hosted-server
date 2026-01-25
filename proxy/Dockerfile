FROM docker.io/jc21/nginx-proxy-manager:latest

# Set timezone
ENV TZ=Australia/Melbourne

# Expose ports
EXPOSE 80 81 443

# Labels for Glance dashboard integration
LABEL glance.name="Nginx Proxy Manager" \
      glance.icon="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/nginx-proxy-manager.svg" \
      glance.description="Reverse proxy management tool" \
      glance.url="http://npm.tars.home"
