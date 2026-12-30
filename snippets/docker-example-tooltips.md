1. Mount the docker socket. Used to start and stop containers. See the [Docker Socket Proxy page](https://minituff.github.io/nautical-backup/docker-socket-proxy) for more information.
2. Mount the `source` directory.
3. Mount the `destination` directory.
4. *TIP*: Avoid using "quotes" in the enviornment variables.
5. Scheduled time to run backups. Use [this website](https://crontab.guru) to help pick a CRON schedule, or paste one into the [Aarrange cron tool](https://aarrange.com/cron-expression-generator) to read it in plain words.
    * Default = `0 4 * * *` - Every day at 4am.
6. Containers to skip for backup. A comma-separated list.
7. It is recommended to avoid using the `latest` tag.
    * This project is under active development, using a exact tag can help avoid updates breaking things.
8. Set the time-zone. See this [Wikipedia page](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) for a list of available time-zones.
9. Configuration folder. This directory will will Nautical's internal database which stores metrics and history.