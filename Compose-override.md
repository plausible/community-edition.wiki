This guide covers how Plausible can be configured and re-configured with compose override file to avoid Git merge conflicts. This file can be used both to extend and [replace](https://docs.docker.com/reference/compose-file/merge/#replace-value) the default Docker Compose configuration with custom options. In this example we first extend the default `compose.yml` with an extra environment variable.

1. Create the "override" compose file.

    ```console
    $ cat > compose.override.yml << EOF
    services:
      plausible:
        environment:
          - EXTRA_CONFIG_PATH=/app/my_config.exs
          - RDS_CACERTFILE=/app/rds_ca.pem
        volumes:
          - ./my_config.exs:/app/my_config.exs
          - ./rds_ca.pem:/app/rds_ca.pem
    EOF
    ```

1. Create custom Elixir configuration file.

    ```elixir
    import Config

    config :plausible, Plausible.Repo,
      ssl: [cacertfile: System.fetch_env!("DB_CACERTFILE_PATH")]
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

1. Check that we haven't changed any tracked files.

   ```console
   $ git status
   On branch v2.1.2
   nothing to commit, working tree clean
   ```