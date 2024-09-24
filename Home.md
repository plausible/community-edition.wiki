This wiki provides guides and information to help you self-host and manage Plausible CE. Below is a list of available topics with descriptions to assist you in navigating the resources.

### [Configuration](configuration.md)
An overview of environment variables available to configure your self-hosted Plausible CE instance.

### [Reverse Proxy](reverse-proxy.md)
Steps to set up a reverse proxy (e.g., Nginx or Caddy) for Plausible CE, ensuring secure HTTPS access and proper traffic routing.

### [Compose Override](compose-override.md)
Learn how to use the `compose.override.yml` file to customize your Docker configuration for Plausible without modifying the default `compose.yml`. This enables local changes without affecting future updates.

### [Google Integration](google-integration.md)
Instructions for integrating Google services, such as Google Search Console and Google Analytics, into your Plausible CE instance for enhanced insights.

### [MaxMind Integration](maxmind-integration.md)
A guide on integrating the free MaxMind GeoLite2 database with Plausible CE to improve location-based analytics.

### [Upgrade](upgrade.md)
An overview of how to upgrade your Plausible CE instance to new versions.

### [Upgrade PostgreSQL](upgrade-postgresql.md)
Specific steps for upgrading PostgreSQL between major versions.

---

If you have any questions or need community support, please check out the following resources:

- **[GitHub Releases](https://github.com/plausible/analytics/releases)**: Stay updated with the latest Plausible CE releases and announcements.
- **[GitHub Discussions](https://github.com/plausible/analytics/discussions/categories/self-hosted-support)**: Join the community discussions for questions, advice, and support. When seeking help, please provide details about your issue, including the steps you took, your `compose.yml` and `compose.override.yml` configurations, and your `.env` file, along with any other relevant information.
