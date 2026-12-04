# Week 6 – Docker, SearXNG, Nginx and HTTPS

Linux course – Week 6 assignment.

## Project Overview

In this assignment, I installed Docker on my Ubuntu server, deployed the SearXNG search engine in a Docker container, and configured Nginx as a reverse proxy.

I also configured a custom DNS hostname, installed a TLS certificate, and created two separate Nginx virtual hosts for HTTP and HTTPS.

The project runs on my CSC cPouta virtual machine.

## 1. Docker Installation

I installed Docker on Server A (Ubuntu Linux) using the Ubuntu package manager.

```bash
sudo apt update
sudo apt install docker.io
```

I verified that Docker was installed and running.

## 2. SearXNG Container

I downloaded the official SearXNG Docker image:

```bash
sudo docker pull searxng/searxng:latest
```

I started the container with the following command:

```bash
sudo docker run -d \
  --name searxng \
  --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  --memory=512m \
  --cpus=1 \
  searxng/searxng:latest
```

The container runs on port 8080, which is bound to the server's loopback interface (`127.0.0.1`). This means that the container's port is not directly exposed to the internet.

I verified that the container was running with:

```bash
sudo docker ps
```

![Docker ps screenshot](docker-ps.png)

I also checked the container's CPU and memory usage:

```bash
sudo docker stats --no-stream searxng
```

![Docker stats screenshot](docker-stats.png)

## 3. Nginx Reverse Proxy

I configured Nginx to forward requests from `/salainenhakukone/` to the SearXNG container running locally on port 8080.

The reverse proxy uses the following configuration:

```nginx
location = /salainenhakukone {
    return 301 /salainenhakukone/;
}

location ^~ /salainenhakukone/ {
    proxy_pass http://127.0.0.1:8080/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Prefix /salainenhakukone;
}
```

I also configured the SearXNG base URL so that its CSS and other static files load correctly through the reverse proxy.

**SearXNG search engine:**

http://193.166.24.141/salainenhakukone/

## 4. DNS Configuration

I reserved the following DNS hostname:

`srv082.dyn.oulu.net`

I updated its DNS A record using the Hurricane Electric Dynamic DNS API.

The hostname points to Server A's public IP address:

`193.166.24.141`

I verified the DNS record using:

```bash
dig @1.1.1.1 +short srv082.dyn.oulu.net A
```

The DNS password is not included in this repository.

## 5. TLS Certificate and HTTPS

I downloaded the course-provided wildcard TLS certificate for `*.dyn.oulu.net`.

I installed the certificate and private key in a protected directory on the server.

I verified the certificate's hostname, validity dates, and matching private key using OpenSSL.

I also added an inbound TCP port 443 rule to the CSC cPouta security group.

After configuring Nginx, I tested the HTTPS website in a browser and confirmed that the connection was secure.

**HTTPS website:**

https://srv082.dyn.oulu.net

## 6. Nginx Virtual Hosts

I created two separate Nginx virtual hosts with different hostnames, ports, document roots, and website content.

### HTTPS Virtual Host

- **Hostname:** `srv082.dyn.oulu.net`
- **Protocol:** HTTPS
- **Port:** 443
- **Document root:** `/var/www/viikko6-https`
- **TLS certificate:** Wildcard certificate for `*.dyn.oulu.net`

**Website:** https://srv082.dyn.oulu.net

### HTTP Virtual Host

- **Hostname:** `fip-193-166-24-141.kaj.poutavm.fi`
- **Protocol:** HTTP
- **Port:** 80
- **Document root:** `/var/www/viikko6-http`
- **Content:** A separate HTML website

**Website:** http://fip-193-166-24-141.kaj.poutavm.fi

The two virtual hosts display different English-language pages.

I tested the Nginx configuration before applying the changes:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

The existing course websites remain operational.

## 7. Week 6 Documentation Website

I created an English-language documentation page with links to the previous assignments, the SearXNG search engine, Docker screenshots, and the HTTP and HTTPS virtual hosts.

**Week 6 documentation:**

http://193.166.24.141/viikko6/

## 8. Backup Verification

I verified that the automatic website backups from Server A to Server B were still working.

The backup log showed successful hourly backups.

I also confirmed that the Week 6 documentation file (`viikko6/index.html`) was included in the backup stored on Server B.

The separate HTTP and HTTPS document roots are outside the `/var/www/html/` directory covered by this existing backup job.

## 9. Testing and Results

The following checks were completed successfully:

- Docker container running.
- Docker CPU and memory statistics collected.
- SearXNG search engine accessible through the Nginx reverse proxy.
- DNS hostname resolving to the correct public IP address.
- HTTPS website opening with a secure connection.
- HTTP virtual host displaying separate content.
- English-language website content.
- Previous course websites still working.
- Hourly website backup functioning.

## Project Links

- [Week 6 Documentation](http://193.166.24.141/viikko6/)
- [SearXNG Search Engine](http://193.166.24.141/salainenhakukone/)
- [HTTPS Virtual Host](https://srv082.dyn.oulu.net)
- [HTTP Virtual Host](http://fip-193-166-24-141.kaj.poutavm.fi)

---

**Linux Course – Week 6**

Docker · SearXNG · Nginx · DNS · HTTPS · Virtual Hosts
