# myip

A simple Node.js API to get client IP address and ASN.

If you don't want to run a server, see [Alternative: Cloudflare Worker](#alternative-cloudflare-worker).

## Setup

Create `.env` with the following content:
```bash
MYIP_TOKEN=your_token
MYIP_MM_USER=your_maxmind_user
MYIP_MM_KEY=your_maxmind_key
MYIP_PORT=8888
# Download database once (not on every restart)
MYIP_DB_ONCE=1
# Set to 1 to refresh database without starting the app (default: 0)
MYIP_DB_REFRESH_ONLY=0
# TLS cert paths (optional; defaults to self-signed cert for localhost testing)
MYIP_SSL_KEY=<path-to-letsencrypt-privkey.pem>
MYIP_SSL_FULLCHAIN=<path-to-letsencrypt-fullchain.pem>
```

Install Node.js, nvm, pnpm, and project dependencies (Node pinned in [.nvmrc](.nvmrc), pnpm in [Makefile](Makefile)):

```bash
sudo apt install make
make install  # Install nvm, Node.js, pnpm, and project dependencies
```

For localhost testing, generate a self-signed TLS certificate (stored in `tmp/`, gitignored):

```bash
make cert
```

The certificate defaults are pre-wired in `docker-compose.yaml` (`MYIP_SSL_KEY`, `MYIP_SSL_FULLCHAIN`), so no `.env` changes are needed for local runs. Use `curl -sk` or `wget --no-check-certificate` to accept the self-signed cert (see [Usage](#usage)).

## Version Management

All pinned versions (Node.js, pnpm) live in one place — the top of [Makefile](Makefile). After editing those values, run `make sync` to propagate them to `.nvmrc` and `package.json`:

```bash
make sync
```

See [PNPM_SECURITY.md](PNPM_SECURITY.md) for pnpm usage, security policy, and package management commands.

## Docker

```bash
make build      # Build the Docker image
make run        # Build and run in foreground
make start      # Build and start as daemon
make restart    # Build and restart as daemon
make stop       # Stop
make refresh    # Refresh the MaxMind database (if needed)
make test       # Build, start, and test the API
```

## Usage

```bash
header="Authorization: Bearer your_token"
# Note: --no-check-certificate is only needed for http; remove it when using HTTPS
wget -qO- --no-check-certificate --header="${header}" http://localhost:8888
curl -sk http://localhost:8888 -H "${header}"
# Outputs:
# {"ip":"your_ip","asn":"your_asn"}
# {"error":"Not found"}
```

## Alternative: Cloudflare Worker

A Cloudflare Worker can return the same information without a server, TLS certificate or
MaxMind database, because Cloudflare already knows the network of each caller. It fits in
the free plan.

1. Generate a random suffix for the name and a token:

   ```bash
   openssl rand -hex 6    # name suffix
   openssl rand -hex 24   # token
   ```

2. In the Cloudflare dashboard, go to **Workers & Pages**, create a Worker from
   **Hello World**, name it `myip-<suffix>` and deploy it.
3. In **Settings > Variables and Secrets**, add a **Secret** named `TOKEN` with the token.
4. Click **Edit code**, replace everything with this and deploy:

   ```js
   export default {
     async fetch(request, env) {
       const auth = request.headers.get("Authorization");
       if (!env.TOKEN || auth !== `Bearer ${env.TOKEN}`) {
         return new Response("Not found", { status: 404 });
       }
       return Response.json({
         ip: request.headers.get("CF-Connecting-IP"),
         asn: request.cf?.asOrganization ?? "unknown",
         as_number: request.cf?.asn ?? 0,
       });
     },
   };
   ```

5. Test it:

   ```bash
   curl -s https://myip-<suffix>.<subdomain>.workers.dev -H "Authorization: Bearer your_token"
   # {"ip":"203.0.113.10","asn":"Example ISP","as_number":64500}
   ```

Differences from the Node.js version:

* It also returns `as_number`, which is more stable to check than the provider name.
* A wrong or missing token gets `404 Not found` instead of `403`.
* The free plan allows 100,000 requests per day, shared by all Workers in the account.
  Requests with a wrong token also count, so keep the Worker's address private.

## References

* https://dev.maxmind.com/geoip/updating-databases
* https://www.maxmind.com/en/accounts/current/geoip/downloads
* https://developers.cloudflare.com/workers/
