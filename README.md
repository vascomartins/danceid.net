# danceid.net

The DanceID website. Served by the Caddy of the Lusitango server (same machine, free HTTPS).

- `public/`: the website (plain HTML and CSS, no scripts). Changes go live after `./scripts/update.sh` on the server.
- `site.caddy`: how Caddy serves it (danceid.net, www redirects to it).

On the server (once):

```bash
sudo mkdir -p /opt/sites && sudo chown $USER /opt/sites
git clone https://github.com/vascomartins/danceid.net /opt/sites/danceid.net
cd /opt/lusitango && echo "SITES_DIR=/opt/sites" >> .env && ./scripts/update.sh
```

DNS at Namecheap: `@` ALIAS and `www` CNAME to `lusitango.duckdns.org.` (follows the server's home IP).
