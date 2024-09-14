This guide covers how Plausible can be configured with compose override file to avoid git merge conflicts. This file can be used both to extend and [replace](https://docs.docker.com/reference/compose-file/merge/#replace-value) your compose config with custom options. In this example we first extend the default `compose.yml` with an extra environment variable and then override it by unpublishing HTTPS port.

1. Create the "override" compose file.

    ```console
    $ cat > compose.override.yml << EOF
    services:
      plausible:
        environment:
          - SMTP_HOST_ADDR
    EOF
    
    $ echo "SMTP_HOST_ADDR=smtp.gmail.com" >> .env
    ```

1. Check that Docker Compose recognizes our override file.

   ```console
   $ docker compose config
   ...
   services:
     plausible:
       ...
       environment:
         BASE_URL: https://plausible.example.com
         HTTP_PORT: "80"
         HTTPS_PORT: "443"
         SECRET_KEY_BASE: As0fZsJlUpuFYSthRjT5Yflg/NlxkFKPRro72xMLXF8yInZ60s6xGGXYVqml+XN1
         SMTP_HOST_ADDR: smtp.gmail.com
   ...
   ```

1. Now edit the override file to unpublish the HTTPS port (useful in reverse-proxy scenarios).

   ```console
   $ cat > compose.override.yml << EOF
   services:
     plausible:
       ports: !override
         - 8000:\${HTTP_PORT}
   EOF
   ```

1. Check that Docker Compose recognizes overrides as well.

   ```console
   $ docker compose config
   ...
   services:
     plausible:
       ...
       ports:
         - mode: ingress
           target: 80
           published: "8000"
           protocol: tcp
   ...
   ```

1. Check that we haven't changed any tracked files.

   ```console
   $ git status
   On branch v2.1.2
   nothing to commit, working tree clean
   ```