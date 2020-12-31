This page explain how to get started with the EnderChest's client. To import it in your project, check the [main page](https://github.com/Iltotore/EnderChest#client)

# Concurrency programming
Once you installed it, you need to understand the concept of concurrency programming. Basically, concurrency is when the program is doing multiple tasks in the same time asynchronously. Check a more detailled example [here](https://www.toptal.com/software/introduction-to-concurrent-programming).

Most of the client's methods return a Future allowing you to chain asynchronous actions and callbacks.

# Use the client
## Creating the client
The EnderClient requires two main parameters: the server address and a FileAnalyzer instance.

Let's create a new FileAnalyzer:
```scala
val analyzer = new FileAnalyzer(root)
```
Where `root` is the java.nio.Path to the download directory.

You can also specify the `exclude` predicate and the `maxDepth`:
```scala
val analyzer = new FileAnalyzer(root, exclude = _.startsWith(".root\\shaderpacks\\"), maxDepth = Option(20))
```

**Note: excluding a file will prevent the client to remove it but it will not prevent the client to download required files.**

You can now instantiate the EnderClient class. Use EnderClient#apply companion method to set defaults options.
```scala
val client = EnderClient("https://localhost:8080/" /*The default server port is 8080*/, analyzer)
```

## Indexing files
Before checking for updates, you need to scan and index wanted files to know what update, what download and what remove. You can simply doing this by using EnderClient#checkFiles.

```
client.checkFiles()
```

The checkFiles method returns a Future[Int] where the Int represent the indexed files count. This allows you to do actions asynchronously after file indexing. This also means that the executing thread will not be blocked:
```scala
client.checkFiles.onComplete {
  case Success(count) => println(s"Indexed $count files") //Print the indexed files count if the operation succeeds.

  case Failure(exception) => exception.printStackTrace() //Print caught exception if the operation fails.
}
```


## Updating files
After indexing files, you can now update them and download missing files from the server. You just need to use EnderClient#update.

If you wish to update directly after file checking, you can merge the update future with the first one.

Without intermediary action:
```scala
client.checkFiles.flatMap(_ => client.update).onComplete {
  case Success(done) => println("Successfully downloaded files.")

  case Failure(exception) => exception.printStackTrace() //Print caught exception if the operation fails.
}
```

With intermediary action:
```scala
client.checkFiles.flatMap(count => {
    println(s"Indexed $count files")
    client.update
  })
  .onComplete {
    case Success(done) => println("Successfully downloaded files.")

    case Failure(exception) => exception.printStackTrace() //Print caught exception if the operation fails.
  }
```

### The Progress API
Since 1.2, you can execute a function at each file download, byte string download, or file deletion by simply creating appropriated implicit values:
```scala
implicit val onFileDownload: FileDownloadAction = file => println("Downloading " + file.getName)
implicit val onFileDeletion: FileDeleteAction = file => println("Deleting " + file.getName)
implicit val onBytesDownload: ByteDownloadAction = (downloaded, max) => println(s"Downloaded ${downloaded.doubleValue/max}%")

...

client.update() //Note that EnderClient#update need to be able to access these implicits values.
```

You can now use EnderClient basics !