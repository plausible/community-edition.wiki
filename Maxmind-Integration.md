> [!WARNING]
> Using city-level databases like MaxMind's GeoLite2-City requires ~1GB more RAM.

This guide shows how to add city-level geolocation to Plausible in three easy steps!

1. Create an account: https://www.maxmind.com/en/geolite2/signup

2. Generate a new license key
![after-account-create](https://github.com/user-attachments/assets/07d29b48-5972-487c-8f58-5ca6fa09e399)
![before-generate](https://github.com/user-attachments/assets/24365099-46a5-430d-8cf8-f6849160e86c)
![generate](https://github.com/user-attachments/assets/62c40f45-7dd3-43e4-a461-40e47c782474)
![after-generate](https://github.com/user-attachments/assets/4a96bbdf-0707-4026-9798-3179077c2358)

3. Add [MAXMIND_LICENSE_KEY](./configuration#maxmind_license_key) and [MAXMIND_EDITION](./configuration#maxmind_edition) environmental variables to your environment or compose file and restart the container.

    ```console
    $ cd plausible-ce

    $ cat compose.override.yml
    services:
      plausible:
        environment:
          - MAXMIND_LICENSE_KEY
          - MAXMIND_EDITION

    $ echo "MAXMIND_LICENSE_KEY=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" >> .env
    $ echo "MAXMIND_EDITION=GeoLite2-City" >> .env

    $ docker compose up -d
    $ docker compose exec plausible env | grep MAXMIND_LICENSE_KEY
    MAXMIND_LICENSE_KEY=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
    ```

Done! Now the geolocation databases would be automatically downloaded and kept up to date.