# Run Docker container with local registry

[Documentation](https://distribution.github.io/distribution/)


## Installation

`docker run -d -p 5001:5000 --restart always --name registry registry:2`

## How to use

`docker pull imagename --from docker.io i.e.`
`docker tag ubuntu localhost:5001/imagename_local`
`docker push localhost:5001/imagename_local  --load in local registry`

## How to see the local registry images

`http://localhost:5001/v2/_catalog`

## Run the container
`docker run --name mycontainername -d -p 5002:8080 localhost:5001/imagename_local`