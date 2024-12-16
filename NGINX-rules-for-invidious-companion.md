RAW NGINX rules:

```
location /latest_version {
   proxy_pass http://127.0.0.1:8282;
}

location ~ /api/manifest {
   proxy_pass http://127.0.0.1:8282;
}
```