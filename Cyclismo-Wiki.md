# Development

## Wireless debug

Useful when you want to develop with a USB OTG cable + ANT stick connected.

1. Enable ADB over network in developer options
2. Run ```adb connect host:port``` on host

## Out of memory during gradle build

in ~/.gradle/gradle.properties:

org.gradle.jvmargs=-Xmx1536M