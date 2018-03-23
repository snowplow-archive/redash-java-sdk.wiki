This page refers to version 0.1.0+ of the Redash Java SDK.

## Contents

- 1 [Overview](#overview)
- 2 [Integration options](#integration-options)
  - 2.1 [Compatibility](#compatibility)
  - 2.2 [Dependencies](#dependencies)
- 3 [Setup](#setup)
  - 3.1 [Hosting](#hosting)
  - 3.2 [Maven](#maven)
  - 3.3 [Gradle](#gradle)
  - 3.4 [SBT](#sbt)

<a name="overview" />

## 1. Overview

The [Redash Java SDK](https://github.com/snowplow-incubator/redash-java-sdk) lets you manage your Redash servers programatically.

Ready? Let's get started.

[Back to top](#top)

<a name="integration-options" />

## 2. Integration options

<a name="compatibility" />

### 2.1 Compatibility

The Redash Java SDK has been built and tested using JDK8 (JRE 1.8), so should work within any Java application built using JDK8 and upwards.

It has been tested with the following versions of Redash:

- 3.0.0+b3134

[Back to top](#top)

<a name="dependencies" />

### 2.2 Dependencies

To minimize jar bloat, we have tried to keep external dependencies to a minimum. For the full list of dependencies, please see our [Gradle build file][gradle-build].

[Back to top](#top)

<a name="setup" />

## 3. Setup

<a name="hosting" />

### 3.1 Hosting

The SDK is published to Snowplow's [Bintray Maven repository][bintray-maven-snplow], which should make it easy to add it as a dependency into your own Java app.

The current version of the Redash Java SDK is 0.1.0.

<a name="maven" />

### 3.2 Maven

If you are using Maven for building your Java application, then add the following code into your `HOME/.m2/settings.xml` to be able to use this repository:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<settings xsi:schemaLocation='http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd'
          xmlns='http://maven.apache.org/SETTINGS/1.0.0' xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'>
    
    <profiles>
        <profile>
            <repositories>
                <repository>
                    <snapshots>
                        <enabled>false</enabled>
                    </snapshots>
                    <id>bintray-snowplow-snowplow-maven</id>
                    <name>bintray</name>
                    <url>https://snowplow.bintray.com/snowplow-maven</url>
                </repository>
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <snapshots>
                        <enabled>false</enabled>
                    </snapshots>
                    <id>bintray-snowplow-snowplow-maven</id>
                    <name>bintray-plugins</name>
                    <url>https://snowplow.bintray.com/snowplow-maven</url>
                </pluginRepository>
            </pluginRepositories>
            <id>bintray</id>
        </profile>
    </profiles>
    <activeProfiles>
        <activeProfile>bintray</activeProfile>
    </activeProfiles>
</settings>
```

Then add into your project's `pom.xml`:

```xml
<dependency>
  <groupId>com.snowplowanalytics.redash</groupId>
  <artifactId>redash-java-sdk</artifactId>
  <version>0.1.0</version>
  <type>pom</type>
</dependency>
```

<a name="gradle" />

### 3.3 Gradle

If you are using Gradle in your own Java application, then add our Maven repository in your `build.gradle` file:

```groovy
repositories {
    ...
    maven {
        url "https://snowplow.bintray.com/snowplow-maven"
    }
}
```

Then add into the same file:

```groovy
dependencies {
    ...
    // Redash Java SDK
    compile 'com.snowplowanalytics.redash:redash-java-sdk:0.1.0'
}
```

<a name="sbt" />

### 3.4 SBT

The Redash Java SDK is also usable from Scala. Add this to your SBT config:

```scala
// Resolvers
val snowplowBintrayRepo = "Snowplow Bintray Repo" at "https://snowplow.bintray.com/snowplow-maven/"

// Dependency
val redashJavaSdk = "com.snowplowanalytics.redash"  % "redash-java-sdk"  % "0.1.0"
```

Done? Now read the [Javadocs][javadocs] to start managing your Redash server.

[javadocs]: https://snowplow-incubator.github.io/redash-java-sdk/
[gradle-build]: https://github.com/snowplow-incubator/redash-java-sdk/blob/master/build.gradle#L40-L43
[bintray-maven-snplow]: https://bintray.com/snowplow/snowplow-maven
