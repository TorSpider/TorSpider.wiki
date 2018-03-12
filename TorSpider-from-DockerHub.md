# Run TorSpider from DockerHub
## Download the Container
`docker pull torspider/spidernode`

Run the same command to update the container.

## Run the Container
Any of the configuration items in spider.cfg can be configured using environmental variables.  At minimum, you need to set the API_NODE and API_KEY.

`docker run -d --env API_NODE=<node_id> --env API_KEY=<api_key> --name TorSpider torspider/spidernode`

This will run the node as a docker image in the background.

## Checking Logs
Check the logs by interacting with the container.

`docker exec -i -t TorSpider /bin/bash`

Once inside, run `tail -F logs/TorSpider.log`

## Stop the Container
`docker stop TorSpider`

## Delete the Container
`docker rm TorSpider`

