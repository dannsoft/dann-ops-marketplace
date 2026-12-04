# DANN Rules: a working Envoy configuration (`2027.0.x`)

A listener fronting one application, with the check on every route; the first route also asks the `payroll` ruleset's
`run` rule, with the field `team`:

```yaml
static_resources:
  listeners:
  - name: ingress
    address: {socket_address: {address: 0.0.0.0, port_value: 10000}}
    filter_chains:
    - filters:
      - name: envoy.filters.network.http_connection_manager
        typed_config:
          "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
          stat_prefix: ingress
          route_config:
            virtual_hosts:
            - name: fronted
              domains: ["*"]
              routes:
              - match: {prefix: "/payroll/"}
                route: {cluster: app}
                typed_per_filter_config:
                  envoy.filters.http.ext_authz:
                    "@type": type.googleapis.com/envoy.extensions.filters.http.ext_authz.v3.ExtAuthzPerRoute
                    check_settings:
                      context_extensions:
                        dann_realm: acme
                        dann_system: 5f0c1a2e-8a43-4c5e-9b1d-0d6a3c2f7e11
                        dann_ruleset: payroll
                        dann_rule: run
                        team: finance
              - match: {prefix: "/"}
                route: {cluster: app}
                typed_per_filter_config:
                  envoy.filters.http.ext_authz:
                    "@type": type.googleapis.com/envoy.extensions.filters.http.ext_authz.v3.ExtAuthzPerRoute
                    check_settings:
                      context_extensions:
                        dann_realm: acme
                        dann_system: 5f0c1a2e-8a43-4c5e-9b1d-0d6a3c2f7e11
          http_filters:
          - name: envoy.filters.http.ext_authz
            typed_config:
              "@type": type.googleapis.com/envoy.extensions.filters.http.ext_authz.v3.ExtAuthz
              transport_api_version: V3
              failure_mode_allow: false
              grpc_service:
                envoy_grpc: {cluster_name: dann_rules}
                timeout: 5s
          - name: envoy.filters.http.router
            typed_config:
              "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
  clusters:
  - name: dann_rules
    type: STRICT_DNS
    typed_extension_protocol_options:
      envoy.extensions.upstreams.http.v3.HttpProtocolOptions:
        "@type": type.googleapis.com/envoy.extensions.upstreams.http.v3.HttpProtocolOptions
        explicit_http_config: {http2_protocol_options: {}}
    load_assignment:
      cluster_name: dann_rules
      endpoints:
      - lb_endpoints:
        - endpoint: {address: {socket_address: {address: dann-rules, port_value: 9090}}}
  - name: app
    type: STRICT_DNS
    load_assignment:
      cluster_name: app
      endpoints:
      - lb_endpoints:
        - endpoint: {address: {socket_address: {address: app, port_value: 8080}}}
```

This cluster speaks plain HTTP/2. Where `DANN_RULES_ENVOY_TLS_*` is set, give the `dann_rules` cluster Envoy's upstream
TLS transport socket, trusting the certificate the listener presents. A `Check` Envoy cancels after its own timeout is
answered with nothing.

