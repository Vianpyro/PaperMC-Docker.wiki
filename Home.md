Welcome to the PaperMC-Docker wiki!

## TODO: Make a proper Wiki

## Possible issues

### Unable to resolve latest Minecraft version

Logs:

```
Resolved latest Minecraft version:
No stable build found for version !
```

Issue:

The DNS is unable to resolve the APIs domains

Fix:

Use another DNS while yours is broken

```yml
services:
  papermc-server-1:
    dns:
      - 8.8.8.8
```