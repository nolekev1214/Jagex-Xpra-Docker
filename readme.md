# Running
`docker run -d -p 8080:10000 -e XPRA_PASSWORD="password" --privileged ghcr.io/nolekev1214/jamflex:latest`

The username is root and the password is influenced by the `XPRA_PASSWORD` environment variable.

# Building Container Image
`docker build -t=jamflex:latest .`

# Building the Zarf Package
TODO