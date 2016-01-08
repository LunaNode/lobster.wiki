Create an API key from https://manager.linode.com/profile/api and set these keys:

* **name**: a label for the region
* **type**: set to "linode"
* **region**: integer region identifier (https://www.linode.com/api/utility/avail.datacenters)
* **api_key**: the 64-character API key

Example:

			{
				"name": "Linode NJ",
				"type": "linode",
				"region": "6",
				"api_key": "API KEY"
			}

## Images

The image identification contains two parts separated by a colon. The first part is either "distribution" or "image", and the second part is the relevant integer ID.