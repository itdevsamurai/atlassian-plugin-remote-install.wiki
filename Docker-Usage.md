# Docker usage

## Quick start

```shell
docker run --rm -it \
    ghcr.io/itdevsamurai/atlassian-plugin-remote-installation-docker \
    install-plugin-server \
    -url https://jira.example.com \
    -u admin \
    -p passwordhere \
    path/plugin-file.obr
```

## Arguments

To view possible arguments, just add `--help` at the end of the command, it is self-explained.