# omniroute-clever-cloud

Deployment configuration for running [OmniRoute](https://hub.docker.com/r/diegosouzapw/omniroute) (`diegosouzapw/omniroute:3.8.48`) on [Clever Cloud](https://www.clever-cloud.com/), which builds and runs the app from a Dockerfile in a Git repository.

## What's here

| File | Purpose |
|---|---|
| `Dockerfile` | Pulls the pinned OmniRoute image (`3.8.48`) and exposes port `8080` |

```dockerfile
FROM diegosouzapw/omniroute:3.8.48
EXPOSE 8080
```

## Deploy

1. Create a Docker application on Clever Cloud and link it to this repository.
2. Clever Cloud builds the `Dockerfile` and routes traffic to the exposed port.
3. To upgrade OmniRoute, bump the image tag in the `Dockerfile` and push — Clever Cloud redeploys automatically.

The same image can be run anywhere Docker is available:

```bash
docker build -t omniroute .
docker run -p 8080:8080 omniroute
```

## Author

Mahmoud Mohamed Montaser Helmy — AI Engineer ([@mahmoud-montaser14](https://github.com/mahmoud-montaser14))

## License

MIT — see [LICENSE](LICENSE). OmniRoute itself is a third-party image; see its own project for its license.
