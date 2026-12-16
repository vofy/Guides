# Certbot renew timer

## Povolení a spuštění timeru
```bash
sudo systemctl enable --now certbot-renew.timer
```

## Jak zjistit kdy a za jak dlouho je plánované další spuštění, kdy proběhlo poslední spuštění
```bash
sudo systemctl list-timers --all
```

## Soubory

### [`certbot-renew.service`](certbot-renew.service)

```ini
--8<-- "linux/systemd/certbot-renew/certbot-renew.service"
```

### [`certbot-renew.timer`](certbot-renew.timer)

```ini
--8<-- "linux/systemd/certbot-renew/certbot-renew.timer"
```
