# docker-python-qbittorrent

Run a python script:
```
docker run --rm -d \
    --name python-qbittorrent \
    -v /path/to/script.py:/usr/src/app/qb.py:ro \
    ghcr.io/kmlucy/docker-python-qbittorrent
```
