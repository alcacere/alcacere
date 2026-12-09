<div align="center">

<img src="assets/banner.svg" alt="Alex Caceres. Systems, networks and low-level C. 42 Madrid" width="100%" />

![42 Madrid](https://img.shields.io/badge/42-Madrid-000000?style=for-the-badge&logo=42&logoColor=white)
![Focus](https://img.shields.io/badge/focus-systems%20%26%20networks-0A66C2?style=for-the-badge)

</div>

---

### Profile

- **Background:** network & telecom infrastructure technician.
- **Education:** 42 Madrid Common Core (software & systems engineering), since February 2025.
- **Systems programming in C:** processes, pipes and signals, POSIX threads and mutexes, memory management, and graphics with MiniLibX.
- **Infrastructure:** containerised services with Docker Compose, NGINX reverse proxy with TLS, databases, caching, monitoring with Prometheus, and VM provisioning with Vagrant and Packer.
- **Security:** web application firewall (ModSecurity) and secrets management (HashiCorp Vault), built for the ft_transcendence team project together with its WebSockets module.

### Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,linux,bash,docker,nginx,redis,wordpress,prometheus,ts,git,githubactions&perline=12" alt="C, C++, Linux, Bash, Docker, NGINX, Redis, WordPress, Prometheus, TypeScript, Git, GitHub Actions" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Alpine-0D597F?style=flat-square&logo=alpinelinux&logoColor=white" alt="Alpine" />
  <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white" alt="MariaDB" />
  <img src="https://img.shields.io/badge/Vagrant-1868F2?style=flat-square&logo=vagrant&logoColor=white" alt="Vagrant" />
  <img src="https://img.shields.io/badge/Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black" alt="HashiCorp Vault" />
</p>

### Team projects: networking and infrastructure

<table>
  <tr>
    <td width="50%" valign="top">

**[webserv](https://github.com/axelcacerest/42_webserv)**: HTTP/1.1 server in C++98, team of 3

A web server written from scratch with no external libraries. It runs one non-blocking `epoll` event loop for every client, is configured like NGINX (`server` blocks, listen ports, per-route rules), and serves static files, uploads and CGI (Python, Bash, Node.js).

**My contribution**
- HTTP module: request parser, chunked transfer decoding, response builder and status codes
- Router with longest-prefix location matching and path resolution
- Cookie and session manager (bonus)
- Hardening: header and line length limits, per-route body size limits, `501` for unknown transfer encodings, HTML-escaped directory listings against XSS

![C++](https://img.shields.io/badge/C%2B%2B98-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![epoll](https://img.shields.io/badge/epoll-non--blocking%20I%2FO-555?style=flat-square)
![HTTP/1.1](https://img.shields.io/badge/HTTP-1.1-555?style=flat-square)

</td>
    <td width="50%" valign="top">

**ft_transcendence**: real-time web game platform, team of 4 <sub>(private team repository)</sub>

Online Battleship with remote 1v1 matches, spectators and an AI opponent. It runs as a full Docker stack behind one HTTPS entry point, with Prometheus, Grafana and ELK for monitoring and logs.

**My contribution**
- **Security module (WAF + Vault):** NGINX with ModSecurity v3 and OWASP CRS v4 in blocking mode, TLS 1.2/1.3 only, security headers and rate limiting. HashiCorp Vault (Raft storage, TLS, AppRole) delivers every secret into read-only in-memory mounts, so no passwords remain in `.env`, compose files or `docker inspect`
- **Real-time layer:** WebSockets with Django Channels and Redis, origin checks against cross-site hijacking, rate limiting and message validation
- **Presence and reconnection:** Redis heartbeats with expiry, a 60-second grace period, and row locking against race conditions
- Backend tests with pytest and a multi-connection match simulator

![NGINX](https://img.shields.io/badge/NGINX-ModSecurity-009639?style=flat-square&logo=nginx&logoColor=white)
![Vault](https://img.shields.io/badge/Vault-secrets-FFEC6E?style=flat-square&logo=vault&logoColor=black)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Django](https://img.shields.io/badge/Django-Channels-092E20?style=flat-square&logo=django&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</td>
  </tr>
</table>

### Gallery

<table>
  <tr>
    <td colspan="3" align="center">
      <a href="https://github.com/alcacere/miniRT"><img src="assets/minirt-cornell-box.jpg" alt="miniRT render of a Cornell box with a glass sphere" width="100%" /></a>
      <br /><sub><b>miniRT</b>: Cornell box with a glass sphere and a bump-mapped sphere, path traced with 900 samples per pixel</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/alcacere/fract-ol"><img src="assets/fractol-mandelbrot.jpg" alt="Mandelbrot set" width="100%" /></a>
      <br /><sub><b>fract-ol</b>: Mandelbrot</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/alcacere/fract-ol"><img src="assets/fractol-julia.jpg" alt="Julia set for c = -0.8 + 0.156i" width="100%" /></a>
      <br /><sub><b>fract-ol</b>: Julia, c = -0.8 + 0.156i</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/alcacere/fract-ol"><img src="assets/fractol-burning.jpg" alt="Burning Ship fractal" width="100%" /></a>
      <br /><sub><b>fract-ol</b>: Burning Ship</sub>
    </td>
  </tr>
</table>

### 42 projects

| Project | Description | Stack |
| :--- | :--- | :--- |
| [**inception**](https://github.com/alcacere/inception) | Docker infrastructure: NGINX/TLS, WordPress, MariaDB, Redis, FTP and Prometheus, on a Vagrant/Packer VM | Docker · Alpine · NGINX |
| [**miniRT**](https://github.com/alcacere/miniRT) | Multithreaded path tracer with BVH, glass, metal and textures | C · pthreads · MiniLibX |
| [**philosophers**](https://github.com/alcacere/philosophers) | Dining philosophers: threads, mutexes, no deadlocks | C · pthreads |
| [**push_swap**](https://github.com/alcacere/new_push_swap) | Sorting with two stacks in as few moves as possible | C · algorithms |
| [**fract-ol**](https://github.com/alcacere/fract-ol) | Interactive Mandelbrot, Julia, Burning Ship and bifurcation explorer | C · MiniLibX |
| [**pipex**](https://github.com/alcacere/pipex) | Shell pipes with `fork`, `dup2` and `execve`, plus here_doc | C · Unix |
| [**get_next_line**](https://github.com/alcacere/get_next_line) | Line-by-line reader with a growable buffer for each fd | C |
| [**ft_printf**](https://github.com/alcacere/ft_printf) | A re-implementation of `printf` | C · variadics |
| [**libft**](https://github.com/alcacere/libft) | Custom C standard library, used across all projects | C |

### Inception architecture

Nine containers built from scratch on Alpine, on one Docker network. NGINX is the only public entry point on port 443.

```mermaid
flowchart LR
    browser([Browser]) -->|HTTPS :443, TLS 1.2/1.3| nginx[NGINX]
    ftpclient([FTP client]) -->|:21, passive 21000-21010| ftp[vsftpd]

    subgraph net [Docker network: inception]
        nginx -->|"*.php, FastCGI :9000"| wp[WordPress + PHP-FPM]
        nginx -->|/adminer| adminer[Adminer]
        nginx -->|/portfolio/| website[Static site, darkhttpd]
        nginx -->|/prometheus/| prom[Prometheus]
        wp --> db[(MariaDB)]
        wp -->|object cache| redis[(Redis)]
        adminer --> db
        prom -->|probes| blackbox[Blackbox exporter]
        ftp -.->|shared volume| wp
    end
```

### Most used languages

<p align="center">
  <img height="165" src="assets/top-langs.svg" alt="Most used languages" />
</p>

---

<div align="center">

42 intra: `alcacere`

</div>
