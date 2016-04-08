Welcome to the crashplan-docker-synology wiki!

At the moment, all core documentation is in this repository's [README](https://github.com/ajkerrigan/crashplan-docker-synology/blob/master/README.md). Until that README is split up and migrated here, this wiki will serve to answer specific questions raised by users.

Common Questions
----------------

> Where is the `.ui_info` file?

This is really two questions:

1. Where does `.ui_info` reside in the Docker *container*?

2. How can I access `.ui_info` from the *host machine*?

Inside a running Docker container, the file path is `/config/id/.ui_info`.

To find the equivalent host path, first run the following command identify which host path is mounted as `/config` inside the container:

    docker inspect --format '{{ (index .Volumes "/config") }}' \
    `docker ps -qf ancestor=ajkerrigan/crashplan`

Relative to that path, look for `id/.ui_info`.