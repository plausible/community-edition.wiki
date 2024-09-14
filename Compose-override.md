This guide covers how Plausible can be configured with compose override file to avoid git merge conflicts.

1. Create the override compose file.

    ```console
    $ cat > compose.override.yml << EOF
    services:
      plausible:
        environment:
          - SMTP_HOST_ADDR
          - 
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

1. Check that we haven't changed any tracked files.

   ```console
   $ git status
   On branch v2.1.2
   nothing to commit, working tree clean
   ```