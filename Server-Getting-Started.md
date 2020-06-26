This page help users to get started with the EnderChest server.

# Installation
Install EnderChest server is pretty simple:
- Download the `server-xxx-withDependencies.jar`
- Run the downloaded jar. Example: `java -jar server-xxx-withDependencies.jar`

# Configuration
Once the first launch, EnderChest will create a directory named by default `files`, and a `config.yml`.

## Add files
You can add your files in the `files` directory. Then use the `reload` command in the console.

## Advanced configuration
The `config.yml` file is a simple YAML file. Settings are commented. Here is a table of different settings:
### Network
Contains all options about remote communication.
- ip: the ip to listen. Default: `localhost`. **Note that you need to use `0.0.0.0` for remote connexions**
- port: the port to listen. Default: `8080`

### File
Contains all options about file management and I/O.
- directory: the directory containing update files. Default: `./files`
- exclude: the exclusion regex, for example, `*.jar` will exclude all jar files. Default: `a^` (= exclude nothing)
- max-depth: the directory depth. A simple security to prevent memory and stack problems if there is too much subdirectories. Default: `20`
- chunk-size: The max count of bytes per file chunk. A bigger value will increase speed but will also increase memory footprint.


# Commands
EnderChest server comes will basic commands to help the user:
- help: Show possible commands
- stop: Stop the server
- reload: Re-index files and reload config.