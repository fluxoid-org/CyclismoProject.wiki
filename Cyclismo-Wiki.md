# Development

A collection of hastily concocted notes which may be relevant to development.

## Pushing a GPX file to the Android Emulator

1. Check an SD card is configured in AVD devices (should be by default)
2. Remount root as r/w: ```mount -o rw,remount rootfs /```
3. From the host push the GPX file across: ```adb push Examples/gpx/Dutchland.gpx /sdcard/```

It should then be possible to import the GPX file in Cyclismo.

## Wireless debug

Useful when you want to develop with a USB OTG cable + ANT stick connected.

1. Enable ADB over network in developer options
2. Run ```adb connect host:port``` on host

## GC overhead limit exceeded during gradle build

```* What went wrong:
Execution failed for task ':Cyclismo:Cyclismo:lint'.
> GC overhead limit exceeded
```

In ~/.gradle/gradle.properties:

```org.gradle.jvmargs=-Xmx1536M```

Subtrees
--------

- Add the appropriate remote:

```
git remote add fluxutils git@github.com:fluxoid-org/FluxUtils.git
```

- pull:

```
git subtree pull --squash -P Cyclismo/libs/FluxUtils fluxutils master
```

- push:

```
git subtree push -P Cyclismo/libs/FluxUtils fluxutils remote_branch
```