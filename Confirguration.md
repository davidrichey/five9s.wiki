Configuring five9s

```
config :five9s,
       configs: :s3, # choice of :yml, :s3 (:s3 recommended to get the most out of five9s)
       s3_bucket: System.get_env("S3_BUCKET"), # required if configs == :s3
       admin_key: "admin", # admin key to update configurations in realtime
       admin_verifier: "verified" # admin verifier key to update configurations in realtime
```
Note: the s3_bucket is where you will place the following config files (if using :yml, this you will add these files to `config/five9s/`

#### External Services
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

#### Incidents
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