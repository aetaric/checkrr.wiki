# Configuration Documentation

All options in the configuration file are optional **except**:

* `checkrr.checkpath`
* `checkrr.database`
* `checkrr.cron`
* One of:
    * `checkrr.ffprobe`
    * `checkrr.ffmpeg-full`
    * `checkrr.ffmpeg-quick`

If `lang` is omitted, it defaults to `en-us`.
If `logs` is omitted, logging defaults to `stdout`.


## Note about checkrr's operation

checkrr operates on files in a read-only context. If it determines that a file should be removed for any reason, it will attempt to find the file in one of your enabled arr services, if any, and if it can match the file in arr, it will submit a removal via the arr service. 

**If you do not want checkrr to take action, do not enable arr services.**

You can run checkrr in a "dry-run" mode by setting all arr services to false and performing a run to see what files it detects as bad prior to letting it loose with your library and with access to *arr.


# `lang`

* **Type:** string
* **Default:** `en-us`
* Sets the language used by the application.

# `checkrr`

## `checkrr.checkpath`
* **Type:** list of strings
* Defines the root directories that Checkrr will scan and process.


## `checkrr.database`

* **Type:** string
* Path to the BoltDB database file used by Checkrr.


## `checkrr.cron`

* **Type:** string
* Cron expression that defines how often Checkrr runs.
* This can be `@daily`,`@weekly`,`@hourly`, etc or the standard cron format


## `checkrr.debug`

* **Type:** boolean
* Enables debug logging when set to `true`.


## `checkrr.csvfile`

* **Type:** string
* Path to a CSV file where detected bad files are written.


## `checkrr.ignorehidden`

* **Type:** boolean
* If `true`, hidden files and directories are ignored.


## `checkrr.requireaudio`

* **Type:** boolean
* If `true`, files must contain an audio stream.


## `checkrr.ffmpeg-full`

* **Type:** boolean
* Enables full `ffmpeg` processing.
* If you do not include one of `checkrr.ffmpeg-full`, `checkrr.ffmpeg-quick`, or `checkrr.ffprobe`, then `checkrr.ffprobe` will be assumed.
    * This is for legacy configuration compatibility. 


## `checkrr.ffmpeg-quick`

* **Type:** boolean
* Enables quick `ffmpeg` processing.
* If you do not include one of `checkrr.ffmpeg-full`, `checkrr.ffmpeg-quick`, or `checkrr.ffprobe`, then `checkrr.ffprobe` will be assumed.
    * This is for legacy configuration compatibility. 


## `checkrr.ffmpeg-quick-seconds`

* **Type:** integer
* Number of seconds used when `ffmpeg-quick` is enabled.
* This is the length of time of the file that ffmpeg will check.


## `checkrr.ffprobe`

* **Type:** boolean
* Enables use of `ffprobe` for media inspection.
* Many features like `requireaudio`, `removevideo`, etc require ffprobe to be enabled.
* If you do not include one of `checkrr.ffmpeg-full`, `checkrr.ffmpeg-quick`, or `checkrr.ffprobe`, then `checkrr.ffprobe` will be assumed.
    * This is for legacy configuration compatibility. 


## `checkrr.ignorepaths`

* **Type:** list of strings
* Paths that will be skipped during scanning.
* This is a "rough match". If you want to ignore all `@eaDir` folders you would add a single `@eadir` entry.


## `checkrr.removevideo`

* **Type:** list of strings
* Video codecs or formats that should be sent to arr services for removal.


## `checkrr.removelang`

* **Type:** list of strings
* Language tags that should be sent to arr services for removal.


## `checkrr.removeaudio`

* **Type:** list of strings
* Audio formats or descriptors that should be sent to arr services for removal.


## `checkrr.ignoreexts`

* **Type:** list of strings
* File extensions that will be ignored during scanning.


# `logs`

Defines logging outputs.
If omitted entirely, logging defaults to `stdout`.

Each logger entry supports:

* `out`: output type (`stdout`, `file`, `syslog`)
* `formatter`: `default` or `json`


## `stdout options`

* `out`: must be `stdout`
* `formatter`: `default` or `json`


## `file options`

* `out`: must be `file`
* `path`: file path to write logs
* `formatter`: `default` or `json`


## `syslog options`

* `out`: must be `syslog`
* `formatter`: `default` or `json`
* `protocol`: e.g., `udp`
* `addr`: syslog server address


# `arr`

Integration with supported *Arr services.

Each entry (e.g., `radarr`, `sonarr`, etc.) supports:

* `process`: boolean — enables integration
* `service`: must be one of: `sonarr`, `radarr`, `lidarr`
* `address`: hostname or IP
* `apikey`: API key for the service
* `baseurl`: base URL path
* `port`: service port
* `ssl`: boolean — use HTTPS
* `mappings`: directory path mappings

## `mappings`

* **Type:** key-value map
* Maps directories between the Arr service and Checkrr.
* The mapping should be the full root path for *arr and where that maps to for checkrr.
* This is only required if docker containers or remote filesystems are involved.

Format:

```
"arr_path": "checkrr_path"
```

# `notifications`

Notification integrations.
Each provider has:

* Service-specific credentials/configuration
* `notificationtypes`: list of event types to send

Possible notification types:

* `reacquire`
* `unknowndetected`
* `startrun`
* `endrun`


## `notifications.discord`

* `url`: webhook URL


## `notifications.healthchecks`

* `url`: Healthchecks endpoint
* `notificationtypes`: must include `startrun` and `endrun`


## `notifications.telegram`

* `apitoken`: bot API token
* `username`: must start with `@` for user delivery
* `chatid`: numeric chat ID

To get your chat ID: Start checkrr, DM the bot, and then trigger a run. Checkrr will log the chatid to the console. Place the chatid value here.


## `notifications.webhook`

* `url`: webhook endpoint


## `notifications.pushbullet`

* `apitoken`
* `devices`: list of device names


## `notifications.pushover`

* `apitoken`
* `recipient`


## `notifications.gotify`

* `url`
* `authtoken`


## `notifications.splunk`

* `url`
* `token`


## `notifications.ntfy`

* `host`
* `topic`
* `token` OR `user` + `pass` (not both)


## `notifications.smtp`

* `host`
* `port`
* `auth.pass`
* `auth.enabled`
* `starttls`
* `ssl`
* `from`
* `to`


# `stats`

Enables metric reporting.
**Warning:** May significantly slow runtime.


## `stats.influxdb1`

* `url`
* `user`
* `pass`
* `bucket`

The bucket must alread exist, checkrr will not attempt to create it.


## `stats.influxdb2`

* `url`
* `token`
* `org`
* `bucket`


## `stats.splunk`

* `address`: HTTP Event Collector endpoint
* `token`: HEC token


# `webserver`

Embedded web server configuration.


## `webserver.port`

* **Type:** integer
* Port the web server listens on.


## `webserver.tls`

* **Type:** boolean
* Enables TLS if `true`.


## `webserver.certs`

* `cert`: path to certificate file
* `key`: path to private key file


## `webserver.baseurl`

* **Type:** string
* Base URL path for the web interface.


## `webserver.trustedproxies`

* **Type:** list of strings
* IP addresses trusted as reverse proxies.
