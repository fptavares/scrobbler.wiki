Starting from version 1.4.0, the Scrobbler app includes support for scrobbling tracks played on BluOS players.

Unfortunately, the app by itself can only monitor what's being played on another device while the app is open. To monitor tracks played even if the app is closed, you need to run a separate server that will monitor the BluOS player independently of the app.

# Running a separate BluOS monitoring server

You will need a computer that is running all the time. That could be a regular PC, a NAS (Network Attached Storage), a Raspberry Pi, etc.

Once you have identified where the server will run, there are two options to run it:
* As a Docker container
* Running/building from source

## Using Docker

There's already [an image available on Docker Hub](https://hub.docker.com/r/ftavares/scrobbler-bluos-monitor) for the BluOS monitoring server, so all you need to do is run it:
```
docker run -dp 8080:8080 ftavares/scrobbler-bluos-monitor
```

This requires Docker to be installed in the machine. Find more information in: https://docs.docker.com/get-started/.

Some NAS already include official support for running Docker containers, like some models from Synology and Qnap.

## From the source

Download the source from GitHub, or clone the repo using git:
```
git clone https://github.com/fptavares/scrobbler.git
```

Change to the BluOS server directory:
```
cd scrobbler/pkgs/bluos_monitor_server
```

Then, run the server:
```
dart bin/server.dart
```

This method requires that you have the Dart SDK installed: https://dart.dev/get-dart.