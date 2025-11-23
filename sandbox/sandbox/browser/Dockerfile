FROM debian:stable

RUN apt-get update && apt-get install -y \
    chromium \
    ca-certificates \
    && useradd -m nonroot \
    && mkdir -p /home/nonroot/.config/chromium/Crashpad \
    && chown -R nonroot:nonroot /home/nonroot

USER nonroot
ENV HOME=/home/nonroot

CMD ["chromium", "--headless", "--disable-gpu", "--no-sandbox"]
