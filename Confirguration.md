Configuring five9s

```
config :five9s,
       configs: :s3, # choice of :yml, :s3 (:s3 recommended to get the most out of five9s)
       s3_bucket: System.get_env("S3_BUCKET"), # required if configs == :s3
       admin_key: "admin", # admin key to update configurations in realtime
       admin_verifier: "verified" # admin verifier key to update configurations in realtime
```
Note: the s3_bucket is where you will place the following config files (if using :yml, this you will add these files to `config/five9s/`

#### external_services.json
These services are used in your platform but are managed by 3rd parties.
```
{
  "external_services": [
    { "name": "Facebook", "status": "error" },
    { "name": "Google", "status": "ok" },
    { "name": "Twitter", "status": "delay" }
  ]
}
```
Options: `name` is the name that will appear on the status page. `status` has three options `ok`, `delay` and `error`

#### incidents.json
Any incidents that are reported with your platform.
```
{
  "incidents": [
    {
      "title": "500 Errors",
      "description": "We are investigating high 500 responses",
      "timestamp": "2017-09-15 18:29:00Z",
      "resolution_at": "2017-09-15 19:18:00Z",
      "resolution": "We fixed it."
    }, {
      "title": "High Response Time",
      "description": "We are investigating higher than usual response time",
      "timestamp": "2017-09-01 00:21:55Z"
    }
  ]
}
```
Options:
  * `title`: the title that will appear on the status page
  * `description`: the description that will appear on the status page
  * `timestamp`: when the incident started
  * `resolution_at` (optional - active incident if not present): the timestamp the incident was resolved
  * `resolution` (optional - active incident if not present): any text to include the resolution


#### maintenance.json
Any maintenance the is scheduled for you platform to undergo.

```
{
  "maintenance": [
    {
      "name": "DB Cleanup",
      "description": "We are going to improve are connection speed to our database",
      "start_time": "2017-10-15T00:20:00Z",
      "end_time": "2017-10-15T00:50:00Z",
      "severity": "major",
      "components": "Backend, API"
    }
  ]
}
```
Options:
  * `name`: the name that will appear on the status page
  * `description`: the description that will appear on the status page
  * `start_time`: the start time of the maintenance window
  * `end_time`: the end time of the maintenance window
  * `severity`: `major` or `minor`
  * `components`: the component of your platform it will affect


#### page.json
The page data the be shown on your status page
```
{
  "statusPageName": "Malartu",
  "statusPageDescription": "Status page for Malartu",
  "image": "https://s3.amazonaws.com/malartu.png"
}
```
Options:
  * `statusPageName`: The name that will appear on the status page title
  * `statusPageDescription`: the description that will display on the status page
  * `image`: image url to display on the status page



#### pings.json
Pings will send a http request every minute to URLs you set up to report uptime.
```
{
  "pings": [
    {
      "name": "API",
      "url": "http://localhost:4000/v0",
      "status": 200,
      "malartu": {
        "uid": "uptime"
      },
      "zapier": "http://localhost:200/v0"
    },
    {
      "name": "APP",
      "url": "http://localhost:4000/url",
      "status": 200
    }
  ]
}
```
Options:
  * `name`: The name of the ping that will display on the graphs ie API, Backend, etc.
  * `url`: the URL to ping
  * `malartu`: (optional) Use the [Malartu](https://www.malartu.co/) to persist and report you ping data
    * `uid`: (optional) The [Malartu](https://www.malartu.co/) metric uid to save the data to
  * `zapier`: (optional) the [Zapier](https://zapier.com/) endpoint to post data to in order to create a zapier workflow