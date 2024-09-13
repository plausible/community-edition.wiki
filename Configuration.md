Plausible CE is configured with environment variables, by default supplied via [environment file:](https://docs.docker.com/compose/environment-variables/)

```console
$ touch .env
$ echo "BASE_URL=https://plausible.example.com" >> .env
$ echo "SECRET_KEY_BASE=$(openssl rand -base64 48)" >> .env

$ cat .env
BASE_URL=https://plausible.example.com
SECRET_KEY_BASE=As0fZsJlUpuFYSthRjT5Yflg/NlxkFKPRro72xMLXF8yInZ60s6xGGXYVqml+XN1
```

---

## Required

#### BASE_URL

Configures the base URL to use in link generation and Cross-Site WebSocket Hijacking (CSWSH) checks, doesn't have any defaults and needs to be provided.

```env
BASE_URL=https://plausible.example.com
```

---

#### SECRET_KEY_BASE

Configures the secret used for sessions in the dashboard and for generating other secrets like TOTP Vault Key. It doesn't have any defaults and needs to be provided.

It can be generated with OpenSSL:

```console
$ openssl rand -base64 48
GLVzDZW04FzuS1gMcmBRVhwgd4Gu9YmSl/k/TqfTUXti7FLBd7aflXeQDdwCj6Cz
```
```env
SECRET_KEY_BASE=GLVzDZW04FzuS1gMcmBRVhwgd4Gu9YmSl/k/TqfTUXti7FLBd7aflXeQDdwCj6Cz
```

> [!WARNING]
> Don't use this exact value :)

## Optional

### Registration

#### TOTP_VAULT_KEY

Default: generated from `SECRET_KEY_BASE`

Configures the secret used for encrypting TOTP secrets at rest using AES256-GCM. It can be generated with OpenSSL:

```console
$ openssl rand -base64 32
dsxvbn3jxDd16az2QpsX5B8O+llxjQ2SJE2i5Bzx38I=
```

<sub><kbd>.env</kbd></sub>
```env
TOTP_VAULT_KEY=dsxvbn3jxDd16az2QpsX5B8O+llxjQ2SJE2i5Bzx38I=
```

#### DISABLE_REGISTRATION

Default: `true`

Restricts registration of new users. Possible values are `true` (full restriction), `false` (no restriction), and `invite_only` (only the invited users can register).

---

#### ENABLE_EMAIL_VERIFICATION

Default: `false`

When enabled, new users need to verify their email addressby following a link delivered to their mailbox. Please configure your server for SMTP to receive this email. You can find Plausible's SMTP configuration options under [below.](#email)

If something went wrong you can run this command to verify all users in the database:

```console
$ cd plausible-ce # or wherever you cloned this repo
$ docker compose exec plausible_db psql -U postgres -h localhost -d plausible_db -c "UPDATE users SET email_verified = true;"
```

### Web

#### HTTP_PORT

Default: `8000`

Configures the port to bind the listen socket for the HTTP web server.

#### HTTPS_PORT

Configures the port to bind the listen socket for the HTTPS web server.

---

### Database

Plausible uses PostgreSQL for storing user data and ClickhouseDB for analytics data. Use the following variables to configure them.

---

#### DATABASE_URL

Default: `postgres://postgres:postgres@plausible_db:5432/plausible_db`

Configures the URL for PostgreSQL database.

---

#### CLICKHOUSE_DATABASE_URL

Default: `http://plausible_events_db:8123/plausible_events_db`

Configures the URL for ClickHouse database.

### Google

For step-by-step integration with Google [see our guide.](../google-integration)

#### GOOGLE_CLIENT_ID

The Client ID from the Google API Console for your project. Not set by default.

<sub><kbd>.env</kbd></sub>
```env
GOOGLE_CLIENT_ID=140927866833-002gqg48rl4iku76lbkk0qhu0i0m7bia.apps.googleusercontent.com
```

---

#### GOOGLE_CLIENT_SECRET

The Client Secret from the Google API Console for your project. Not set by default.

<sub><kbd>.env</kbd></sub>
```env
GOOGLE_CLIENT_SECRET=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
```

### IP Geolocation

Plausible CE uses the country database created by [db-ip](https://db-ip.com/) for enriching analytics data with visitor countries. The database is shipped within the container image and country data collection happens automatically.

Optionally, you can provide a different database. For example, you can use [MaxMind](https://www.maxmind.com) services and [enable city-level geolocation.](../maxmind-integration)

---

#### IP_GEOLOCATION_DB

Default: `/app/lib/plausible-0.0.1/priv/geodb/dbip-country.mmdb.gz`

This database is used to lookup GeoName IDs for IP addresses. If not set, defaults to the [file](https://github.com/plausible/analytics/blob/v2.0.0/Dockerfile#L47) shipped within the container image.

---

#### GEONAMES_SOURCE_FILE

Default: [/app/lib/location-0.1.0/priv/geonames.lite.csv](https://github.com/plausible/location/blob/main/priv/geonames.lite.csv)

This file is used to turn GeoName IDs into human readable strings for display on the dashboard. Defaults to the one shipped within the container image.

---

#### MAXMIND_LICENSE_KEY

If set, this ENV variable takes precedence over [IP_GEOLOCATION_DB](#ip_geolocation_db) and makes Plausible download (and keep up to date) a free MaxMind GeoLite2 MMDB of the selected edition. See [our wiki page](#../maxmind-integration) for integration instructions.

---

#### MAXMIND_EDITION

Default: `GeoLite2-City`

MaxMind database edition to use (only if [MAXMIND_LICENSE_KEY](#maxmind_license_key) is set)

### Email

Plausible CE sends transactional emails e.g. account activation, password reset. In addition, it sends non-transactional emails like weekly or monthly reports.

It uses SMTP with an optional [relay](#smtp_host_addr) by default. Alternatively, you can use other [services](https://hexdocs.pm/bamboo/readme.html#available-adapters) such as Postmark, Mailgun, Mandrill or Send Grid to send emails.

[Here's](https://gist.github.com/ruslandoga/c94ce526231fb77930132aaeda3fc3c9) a short guide on using your Gmail account for email delivery.

#### MAILER_ADAPTER

Default: `Bamboo.Mua`

Instead of the default, you can replace this with <kbd>Bamboo.PostmarkAdapter</kbd>, <kbd>Bamboo.MailgunAdapter</kbd>, <kbd>Bamboo.MandrillAdapter</kbd> or <kbd>Bamboo.SendGridAdapter</kbd> and add the appropriate variables.

#### MAILER_EMAIL

Default: `hello@${hostname $BASE_URL}`

The email id to use for as _from_ address of all communications from Plausible.

#### MAILER_NAME

The display name for the sender (_from_).

---

#### SMTP_HOST_ADDR

The host address of your SMTP relay.

#### SMTP_HOST_PORT

Default: `25`

The port of your SMTP relay.

#### SMTP_USER_NAME

The username/email in case SMTP auth is required on your SMTP relay.

#### SMTP_USER_PWD

The password in case SMTP auth is required on your SMTP relay.

---

#### POSTMARK_API_KEY

Enter your Postmark API key.

> [!NOTE]
> You also have to set the [MAILER_EMAIL](#mailer_email) variable which needs to be configured in PostmarkApps sender signatures.

---

#### MAILGUN_API_KEY

Enter your Mailgun API key.

#### MAILGUN_DOMAIN

Enter your Mailgun domain.

#### MAILGUN_BASE_URI

Default: `https://api.mailgun.net/v3`

Mailgun makes a difference in the API base URL between sender domains from within the EU and outside. By default, the base URL is set to <kbd>https://api.mailgun.net/v3</kbd>. To override this you can pass <kbd>https://api.eu.mailgun.net/v3</kbd> if you are using an EU domain.

---

#### MANDRILL_API_KEY

Enter your Mandrill API key.

---

#### SENDGRID_API_KEY

Enter your SendGrid API key.
