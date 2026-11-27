FROM nodered/node-red@sha256:b5adb6c9dd29ab80c852d82bc87daed84e729dcff9b00ca1bf958e6de470f2c1
WORKDIR /data
COPY --chown=node-red:root runtime/package.json runtime/package-lock.json ./
RUN npm ci --omit=dev
COPY --chown=node-red:root runtime/ ./
WORKDIR /usr/src/node-red
ENTRYPOINT ["sh", "-c"]
CMD ["npm start -- --userDir /data"]
