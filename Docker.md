
## Docker Builds Should Be Independent of IP Addresses

...because otherwise they'd have to be rebuilt whenever we want to use on a different server. Therefore, IP addresses (and any other fickle data) should be managed by environment variables, rather than a config file or in-code constants.

The Dockerfile should set any needed environment variables to a default value (which can be overridden when starting a container). The default IP should be on the Docker subnet `172.17.0.2` so that no additional configuration is required to let each Docker process communicate with one another. Even so, it is good practice when starting a Docker container to expose any ports used, to enable communication with _non_-Docker processes also.