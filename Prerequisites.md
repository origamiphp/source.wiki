* [Docker][docker-engine] and [Docker Compose][docker-compose].
* [Mutagen][mutagen] to improve performance because Docker can be [painfully slow on macOS][issue] with some projects.
* [mkcert][mkcert] (optional) to make locally trusted development certificates because the HTTPS has become the norm.

**Last but not least, this package currently only supports macOS**.

<!-- Resources -->
[docker-compose]: https://docs.docker.com/compose/
[docker-engine]: https://docs.docker.com/engine/
[issue]: https://github.com/docker/for-mac/issues/1592
[mkcert]: https://github.com/FiloSottile/mkcert
[mutagen]: https://mutagen.io/