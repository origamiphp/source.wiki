# origami

<p>
  <img src="https://img.shields.io/packagist/php-v/ajardin/origami" alt="PHP version support"/>

  <a href="https://shepherd.dev/github/origamiphp/source" target="_blank">
    <img src="https://shepherd.dev/github/origamiphp/source/coverage.svg" alt="Shepherd results"/>
  </a>

  <a href="https://codecov.io/gh/origamiphp/source" target="_blank">
    <img src="https://img.shields.io/codecov/c/github/origamiphp/source?label=code-coverage" alt="Codecov results"/>
  </a>

  <a href="https://packagist.org/packages/ajardin/origami" target="_blank">
    <img src="https://img.shields.io/packagist/dt/ajardin/origami" alt="Packagist downloads"/>
  </a>
</p>

This toolbox helps you manage local Docker environments for different type of PHP projects. There is a built-in skeleton
for [Drupal][drupal], [Magento 2][magento], [OroCommerce][orocommerce], [Sylius][sylius], and [Symfony][symfony].

It allows you to create a new environment from scratch without impacting the source code of your project. It also
offers the ability to have a global overview of all installed environments and perform actions without having to be in
the project directory. Native commands are still available since this is a wrapper of [Docker Compose][docker-compose].

## 📦 Prerequisites
* [Docker][docker-engine] and [Docker Compose][docker-compose].
* [Mutagen][mutagen] to improve performance because Docker can be [painfully slow on macOS][issue] with some projects.
* [mkcert][mkcert] (optional) to make locally trusted development certificates because the HTTPS has become the norm.

<!-- Resources -->
[docker-compose]: https://docs.docker.com/compose/
[docker-engine]: https://docs.docker.com/engine/
[drupal]: https://drupal.org/
[issue]: https://github.com/docker/for-mac/issues/1592
[magento]: https://magento.com/
[mkcert]: https://github.com/FiloSottile/mkcert
[mutagen]: https://mutagen.io/
[orocommerce]: https://oroinc.com/
[sylius]: https://sylius.com/
[symfony]: https://symfony.com/