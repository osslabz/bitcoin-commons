# Bitcoin Commons

[![License](https://img.shields.io/github/license/osslabz/bitcoin-commons)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/osslabz/bitcoin-commons/build-on-push.yml?branch=dev&label=build&logo=git)](https://github.com/osslabz/bitcoin-commons/actions/workflows/build-on-push.yml)
[![Release](https://img.shields.io/github/actions/workflow/status/osslabz/bitcoin-commons/release.yml?branch=dev&label=release&logo=semanticrelease)](https://github.com/osslabz/bitcoin-commons/actions/workflows/release.yml)
[![Reproducible Builds](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/jvm-repo-rebuild/reproducible-central/master/content/net/osslabz/bitcoin-commons/badge.json)](https://github.com/jvm-repo-rebuild/reproducible-central/blob/master/content/net/osslabz/bitcoin-commons/README.md)
[![Maven Central](https://img.shields.io/maven-central/v/net.osslabz/bitcoin-commons?label=Maven%20Central)](https://central.sonatype.com/artifact/net.osslabz/bitcoin-commons)

Bitcoin address and network helpers that decouple libraries from the underlying [bitcoinj](https://bitcoinj.org/)
implementation.

It is meant to be pulled in transitively, for example by [electrum-client](https://github.com/osslabz/electrum-client).

## Installation

Requires Java 17 or later.

```xml
<dependency>
    <groupId>net.osslabz</groupId>
    <artifactId>bitcoin-commons</artifactId>
    <version>0.4.1</version>
</dependency>
```

### Snapshots

Every push to `dev` publishes the next version as a `-SNAPSHOT` to Central's snapshot repository. Maven doesn't
search that repository by default, so a build that wants a snapshot declares it:

```xml
<repositories>
    <repository>
        <id>central-snapshots</id>
        <url>https://central.sonatype.com/repository/maven-snapshots/</url>
        <releases>
            <enabled>false</enabled>
        </releases>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
```

## License

Apache License 2.0, see [LICENSE](LICENSE).
