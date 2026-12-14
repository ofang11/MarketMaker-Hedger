# MarketMaker-Hedger

A Java simulator for learning fixed income pricing, trading and hedging. See [PROJECT.md](PROJECT.md) for the project scope and progress.

## Build

Use JDK 25 and the Gradle Wrapper. The wrapper downloads the pinned Gradle distribution on its first run.

```sh
./gradlew build
```

If your shell defaults to an older Java version, point `JAVA_HOME` at JDK 25. For Homebrew on macOS, run the build with:

```sh
JAVA_HOME="$(brew --prefix openjdk@25)/libexec/openjdk.jdk/Contents/Home" ./gradlew build
```
