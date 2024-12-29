# Full Plugin Example
You can see a full plugin example at this link:
https://github.com/willrees23/historyx-api-example

# Installation
HistoryX's API is distributed through JitPack.

You will need to use Maven or Gradle to add the API as a dependency.

## Maven

``` xml
<repositories>
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>

<dependency>
    <groupId>dev.wand.HistoryX</groupId>
    <artifactId>api</artifactId>
    <version>{version}</version>
    <scope>provided</scope>
</dependency>
```

## Gradle

```gradle
dependencyResolutionManagement {
	repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
	repositories {
		mavenCentral()
		maven { url 'https://jitpack.io' }
	}
}

dependencies {
	implementation 'com.github.willrees23:historyx-api:1.0.1'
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