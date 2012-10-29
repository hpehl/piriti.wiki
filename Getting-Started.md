# How to get started

# Modules

Actually Piriti consists of these artifacts:
- piriti-user: Contains the annotations, classes and interfaces to map JSON and XML to POJOs.
- piriti-dev: Contains the deferred binding stuff for code generation.
- piriti-restlet: An extension for the Restlet GWT edition. Contains representations which use the readers from Piriti.

# Prerequisites

To use Piriti make sure you have the following dependencies on your classpath:
- [GWT 2.4](http://code.google.com/webtoolkit/)
- [GIN 1.5](http://code.google.com/p/google-gin/)
- [Guice 3.0](http://code.google.com/p/google-guice/)
- [Totoe 0.3](http://code.google.com/p/totoe/)
- [Velocity 1.7](http://velocity.apache.org/engine/releases/velocity-1.7/)
  
For maven users add the following dependencies to your pom (Piriti is in [Maven Central](http://search.maven.org/#search%7Cga%7C1%7Cpiriti)):
    <dependency>
        <groupId>name.pehl</groupId>
        <artifactId>piriti-user</artifactId>
        <version>0.8</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>name.pehl</groupId>
        <artifactId>piriti-dev</artifactId>
        <version>0.8</version>
        <scope>provided</scope>
    </dependency>
    <!-- For Restlet support -->
    <dependency>
        <groupId>name.pehl</groupId>
        <artifactId>piriti-restlet</artifactId>
        <version>0.8</version>
        <scope>provided</scope>
    </dependency>

# Usage

To actually use Piriti make sure that you inherit one or all of the following modules:
    <inherits name="name.pehl.piriti.json.JSON" />
    <inherits name="name.pehl.piriti.xml.XML" />