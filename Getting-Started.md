## Prerequisites
Docker and Docker Compose.
Mutagen to improve performance because Docker can be painfully slow on macOS with some projects.
mkcert (optional) to make locally trusted development certificates because HTTPS has become the norm.
Last but not least, this package currently only supports macOS.

## Installing
You can install `origami` with Composer like any PHP dependency.
```shell script
composer global require ajardin/origami
```

Make sure your Composer global vendor binaries directory is in your `$PATH` environment variable.
```
export PATH="$(composer global config bin-dir --absolute --quiet):$PATH"
```

Once you have installed the binary, you can check the status of the application requirements.
```shell script
origami --verbose
```

* ~[Docker][docker-engine] and [Docker Compose][docker-compose].~
* ~[Mutagen][mutagen] to improve performance because Docker can be [painfully slow on macOS][issue] with some projects.~
* [OrbStack](https://orbstack.dev/) to install Docker and Docker Compose with some performance tweaks.
* [mkcert][mkcert] (optional) to make locally trusted development certificates because the HTTPS has become the norm.

**Last but not least, this package currently only supports macOS**.

<!-- Resources -->
[docker-compose]: https://docs.docker.com/compose/
[docker-engine]: https://docs.docker.com/engine/
[issue]: https://github.com/docker/for-mac/issues/1592
[mkcert]: https://github.com/FiloSottile/mkcert
[mutagen]: https://mutagen.io/


## Usage
1. Open a terminal in the directory of your project
2. Run `origami install`
3. Configure the environment of your choice
4. Run `origami start`
5. Open your favourite browser on https://localhost/

The `var/docker/` directory of your project contains the environment configuration. Feel free to edit it at your
convenience; it is your configuration now. 😉