FROM eceasy/cli-proxy-api:v8.1.34@sha256:f5b2697cf0e36c1194cd2c9ce0ae95525f14a7ba96018df59b9983f7be97af32

COPY config.yaml /CLIProxyAPI/config.yaml
COPY entrypoint.sh /CLIProxyAPI/entrypoint.sh

RUN chmod 0555 /CLIProxyAPI/entrypoint.sh

ENTRYPOINT ["/CLIProxyAPI/entrypoint.sh"]
CMD ["/CLIProxyAPI/CLIProxyAPI", "-config", "/CLIProxyAPI/config.yaml"]
