RAW NGINX rules:

```
location /latest_version {
   proxy_pass http://127.0.0.1:8282;
}

location ~ /api/manifest {
   proxy_pass http://127.0.0.1:8282;
}

```

If invidious companion is hosted on a separate server with a separate domain then add:
```
location /youtubei/v1/player {
   proxy_pass http://127.0.0.1:8282;
}
```

This allows to set that separate domain in "private_url" parameter in the invidious config.