# Prerequisites
* Docker or other container engine
* (Optional) Kubernetes Instance with working `kubectl`
* (Optional) Zarf installation with `zarf init` already ran


# Running OCI Container
`docker run -d -p 8080:10000 -e XPRA_PASSWORD="password" --privileged ghcr.io/nolekev1214/jamflex:latest`

The username is root and the password is influenced by the `XPRA_PASSWORD` environment variable.

# Running the Kubernetes Manifest
`kubectl apply -f manifest.yaml`

The username is root and the password is influenced by the `XPRA_PASSWORD` environment variable located in the `manifest.yaml` file.

Alternatively using podman:
`podman kube play manifest.yaml --net=host`

# Running the Zarf Package
`zarf package deploy oci://ghcr.io/nolekev1214/jamflex-zarf:0.2.0`\
`zarf connect jamflex`

This is the preferred way to run the application as it leverages kubernetes in order to have high uptime.
The username is root and the password is set during the zarf package deployment.

# Removing the Zarf Package
`zarf package remove jamflex-zarf`

# Building Container Image
`docker build -t=jamflex:latest .`

# Building the Zarf Package
`zarf package create .`

Note that this uses the github package respository version of the container and will ignore any local modifications.