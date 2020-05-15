Welcome to the MongoDB Shell wiki!

If you are looking to report an issue, please do so on [our Jira project](https://jira.mongodb.org/projects/MONGOSH).

For specific feature requests, we ask you to submit to [our user voice](https://feedback.mongodb.com/)

## Usage
```shell
$ mongosh [options] [db address]

  Options:
    -h, --help                                 Show this usage information
        --ipv6                                 Enable IPv6 support (disabled by default)
        --host [arg]                           Server to connect to
        --port [arg]                           Port to connect to
        --version                              Show version information
        --shell                                Run the shell after executing files
        --nodb                                 Don't connect to mongod on startup - no 'db address' [arg] expected
        --norc                                 Will not run the '.mongorc.js' file on start up
        --eval [arg]                           Evaluate javascript
        --retryWrites                          Automatically retry write operations upon transient network errors
        --disableImplicitSessions              Do not automatically create and use implicit sessions

  Authentication Options:

    -u, --username [arg]                       Username for authentication
    -p, --password [arg]                       Password for authentication
        --authenticationDatabase [arg]         User source (defaults to dbname)
        --authenticationMechanism [arg]        Authentication mechanism
        --gssapiServiceName [arg] (=mongodb)   undefined
        --gssapiHostName [arg]                 Automatically retry write operations upon transient network errors

  TLS Options:

        --tls                                  Use TLS for all connections
        --tlsCertificateKeyFile [arg]          PEM certificate/key file for TLS
        --tlsCertificateKeyFilePassword [arg]  undefined
        --tlsCAFile [arg]                      Certificate Authority file for TLS
        --tlsCRLFile [arg]                     Certificate Revocation List file for TLS
        --tlsAllowInvalidHostnames             undefined
        --tlsAllowInvalidCertificates          undefined
        --tlsCertificateSelector [arg]         TLS Certificate in system store
        --tlsDisabledProtocols [arg]           Comma separated list of TLS protocols to disable [TLS1_0,TLS1_1,TLS1_2]

  FLE AWS Options

        --awsAccessKeyId [arg]                 AWS Access Key for FLE Amazon KMS
        --awsSecretAccessKey [arg]             AWS Secret Key for FLE Amazon KMS
        --awsSessionToken [arg]                Optional AWS Session Token ID
        --keyVaultNamespace [arg]              database.collection to store encrypted FLE parameters
        --kmsURL [arg]                         Test parameter to override the URL for

  DB Address Examples

        foo                                    Foo database on local machine
        192.168.0.5/foo                        Foo database on 192.168.0.5 machine
        192.168.0.5:9999/foo                   Foo database on 192.168.0.5 machine on port 9999
        mongodb://192.168.0.5:9999/foo         Connection string URI can also be used

  File Names

        A list of files to run. Files must end in .js and will exit after unless --shell is specified.

  Examples

        Start mongosh using 'ships' database on specified connection string:
        $ mongosh mongodb://192.168.0.5:9999/ships

  For more information on mongosh usage: https://docs.mongodb.com/manual/mongo/.
```

## REPL
The MongoDB Shell is built on top of [Node.js REPL](https://nodejs.org/), which means it comes with a few built in features that you might be used to when working in node.
### Editor
You can access the editor with `.editor` to edit more comprehensive multiline functions.
```shell
> .editor
// Entering editor mode (^D to finish, ^C to cancel)
const { Writable } = require('stream');

const myWritable = new Writable({
  write(chunk, encoding, callback) {
    // ...
  },
  writev(chunks, callback) {
    // ...
  }
});
```
### require()
You can require other JavaScript files with common js require. To require globally installed npm packages, make sure your monogsh path is set with:
```bash
mongosh="NODE_PATH=$HOME/.mongodb/mongosh/global_modules/node_modules mongosh $@"
```
To require a file in the mongosh:
```shell
> var _get = require('lodash.get')
```
Node.js core modules (e.g. `fs`, `path`, `util`) are automatically loaded and do not need to be required. For example:
```shell
> var jsonStream = fs.createReadStream('/path/to/json')
```

## Telemetry
The MongoDB Shell collects telemetry data on command and function usage by default. If you’d like to opts out, you can run:
```shell
> disableTelemetry()
```

To enable it back again:
```shell
> enableTelemetry()
```

## History
History is persisted across multiple sessions. If you would like to clear or view your history, history file is stored in `~/.mongodb/mongosh/.mongosh_repl_history`. 

## Exiting the shell
You can exit the shell with either `.exit` or cmd+C/cmd+D (or ctrl+C/ctrl+D on windows).

