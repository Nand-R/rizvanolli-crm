FROM twentycrm/twenty:v2.72.0@sha256:f72faa96e1615a0e0d5f67a3275f38e590283898f84bcb8c402d9a718547095f

COPY --chown=1000 patches/gmail-signature.cjs /app/packages/twenty-server/dist/modules/messaging/message-outbound-manager/drivers/gmail/services/gmail-signature.cjs
COPY --chown=1000 patches/patch-gmail-outbound.mjs /tmp/patch-gmail-outbound.mjs
RUN node /tmp/patch-gmail-outbound.mjs && rm /tmp/patch-gmail-outbound.mjs

CMD ["node", "dist/queue-worker/queue-worker"]
