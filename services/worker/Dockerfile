FROM twentycrm/twenty:v2.75.3@sha256:119adc033a41c2cc20e39e4f4110a970ab0e4a5d217f691667bedf9b62914bc9

COPY --chown=1000 patches/gmail-signature.cjs /app/packages/twenty-server/dist/modules/messaging/message-outbound-manager/drivers/gmail/services/gmail-signature.cjs
COPY --chown=1000 patches/patch-gmail-outbound.mjs /tmp/patch-gmail-outbound.mjs
RUN node /tmp/patch-gmail-outbound.mjs && rm /tmp/patch-gmail-outbound.mjs

CMD ["node", "dist/queue-worker/queue-worker"]
