To find the log file, first find the session ID for the session in question. You can find the token in the initial start up message. The file can be found in `~/.mongodb/mongosh/<sessionId>_log`.

Logs are stored in [ndjson](http://ndjson.org/) format using [pino](https://github.com/pinojs/pino).

For troubleshooting, you can tail your logs as you work, and additionally pipe an ndjson pretty-printer for readability. For example:
```shell
$ npm i -g pino-colada@1.6.1 # an ndjson pretty-printer
$ tail -f ~/.mongodb/mongosh/ef0b8c25a93342b91238e220_log | pino-colada
```
