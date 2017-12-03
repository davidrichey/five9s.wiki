Configuring five9s
```
config :five9s,
       configs: :s3, # :yml, :s3
       s3_bucket: System.get_env("S3_BUCKET"), # required if configs == :s3
       admin_key: "admin",
       admin_verifier: "verified"