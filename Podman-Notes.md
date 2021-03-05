# TODO:
- fully explain how to use `podman pod create`
- Explain how to two podman containers talk to each other

# Podman
## Podman pod
- Use the `create` command to create a pod.
    - **NOTE**: All of the exposed port that you plan on using in your containers must be published when you create the pod

### How Containers in a pod talk to each other:
- https://podman.io/getting-started/network.html#container---container-communication
More or less, they talk to each other by hitting the exposed port on the localhost machine. This means that in the container, you could curl `<hostmachineIP>:<exposed port that hits a containter>`