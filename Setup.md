# Full Plugin Example
You can see a full plugin example at this link:
https://github.com/willrees23/historyx-api-example

# Installation
HistoryX's API is distributed through GitHub packages. You can see all packages on [this page](https://github.com/willrees23/historyx-api/packages/).

You will need to use Maven or Gradle to add the API as a dependency.

## Maven
Adding a repository is not needed, and make sure that `<scope>` is set to `provided`!
``` xml
<dependency>
    <groupId>dev.wand.HistoryX</groupId>
    <artifactId>api</artifactId>
    <version>{version}</version>
    <scope>provided</scope>
</dependency>
```

## Gradle
### Gradle Groovy
```gradle
dependencies {
    implementation 'dev.wand.HistoryX:api:{version}'
}
```

### Kotlin DSL
```gradle
dependencies {
    implementation("dev.wand.HistoryX:api:{version}")
}
```

# Editing plugin.yml
You need to make sure that your plugin depends on HistoryX.

You can do this by adding `depends: [ HistoryX ]` to your plugin.yml.

Here's a full example:
```yaml
name: HistoryXAPI-Example
version: '1.0.0'
main: dev.wand.historyXAPIExample.HistoryXAPIExample
api-version: '1.13'
depends: [ HistoryX ]
```

Now you're ready to start using the API!