# 🐳 Docker Compose Library

A personal collection of tested and reusable **Docker Compose configurations** for services that I use in my infrastructure, homelab, networking, monitoring, and server environments.

The repository will be gradually expanded with new configurations.

> **Note:** Configuration files may require changes to environment variables, network settings, volumes, ports, and passwords before deployment.

---

## 📦 Available Configurations

### 🌐 Network

| Service | Description | Configuration |
|---|---|---|
| Pi-hole | Network-wide DNS filtering and ad blocking | [📄 View Compose](network/pihole/compose.yml) |
| WG-Easy | WireGuard VPN server with Web GUI | [📄 View Compose](network/wg-easy/compose.yml) |

### 📊 Monitoring

| Service | Description | Configuration |
|---|---|---|
| Zabbix | Infrastructure and network monitoring | [📄 View Compose](monitoring/zabbix/compose.yml) |
| Uptime Kuma | Service and uptime monitoring | [📄 View Compose](monitoring/uptime-kuma/compose.yml) |

### 🛠️ Management

| Service | Description | Configuration |
|---|---|---|
| Portainer | Docker container management | [📄 View Compose](management/portainer/compose.yml) |
| Apache Guacamole | Web-based remote access gateway | [📄 View Compose](management/guacamole/compose.yml) |

### 🗄️ Databases

| Service | Description | Configuration |
|---|---|---|
| PostgreSQL | PostgreSQL database server | [📄 View Compose](databases/postgres/compose.yml) |
| MariaDB | MariaDB database server | [📄 View Compose](databases/mariadb/compose.yml) |

---

## 📁 Repository Structure

```text
docker-compose-library/
├── README.md
├── .gitignore
├── network/
│   ├── pihole/
│   │   ├── compose.yml
│   │   ├── .env.example
│   │   └── README.md
│   └── wg-easy/
│       ├── compose.yml
│       ├── .env.example
│       └── README.md
├── monitoring/
│   ├── zabbix/
│   │   ├── compose.yml
│   │   ├── .env.example
│   │   └── README.md
│   └── uptime-kuma/
│       ├── compose.yml
│       └── README.md
├── management/
│   ├── portainer/
│   │   ├── compose.yml
│   │   └── README.md
│   └── guacamole/
│       ├── compose.yml
│       └── README.md
└── databases/
    ├── postgres/
    │   ├── compose.yml
    │   └── README.md
    └── mariadb/
        ├── compose.yml
        └── README.md
```

---

## 🚀 Usage

Clone the repository:

```bash
git clone <repository-url>
cd docker-compose-library
```

Select the required service:

```bash
cd network/pihole
```

If an environment example is provided:

```bash
cp .env.example .env
```

Edit the configuration:

```bash
nano .env
```

Start the service:

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

Stop the service:

```bash
docker compose down
```

---

## 🔐 Security

Sensitive information should **never be committed to the repository**.

Do not store:

- Passwords
- API keys
- Telegram bot tokens
- Private keys
- Access tokens
- Production credentials

Use `.env.example` for configuration templates and keep the actual `.env` file excluded through `.gitignore`.

Example:

```gitignore
.env
*.env

!.env.example
```

---

## ⚠️ Disclaimer

These configurations are primarily created for my own infrastructure and testing environments.

Before using any configuration in production, review:

- Network settings
- Published ports
- Volume paths
- Environment variables
- Passwords and credentials
- Firewall rules
- Docker network configuration

Configurations may require modification for your environment.

---

## 🔄 Repository Status

🚧 **Work in progress**

New Docker Compose configurations and documentation will be added gradually.

---

## 📄 License

You are free to use and modify these configurations for your own infrastructure.
