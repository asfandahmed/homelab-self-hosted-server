FROM grafana/grafana:12.4.0-21230963995@sha256:0dcfa401e448710ec17be2e70ccf6e2d0196ade9040f9d7dbc6056b62225cb51

EXPOSE 3000

ENV GF_SERVER_ROOT_URL=http://grafana.tars.home/ \
    GF_PLUGINS_PREINSTALL=grafana-clock-panel,frser-sqlite-datasource

# Labels for Glance dashboard integration
LABEL glance.name="Grafana" \
      glance.icon="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/grafana.svg" \
      glance.description="Observability and visualization platform" \
      glance.url="http://grafana.tars.home"

