Enable API and get your key from https://my.vultr.com/settings/ (see API tab) and set these keys:

* **name**: a label for the region
* **type**: set to "vultr"
* **region**: backend region integer ID (see https://api.vultr.com/v1/regions/list)
* **api_key**: the API key

Example:

			{
				"name": "Vultr NJ",
				"type": "vultr",
				"region": "1",
				"api_key": "API KEY"
			}