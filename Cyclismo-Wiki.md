# Development

A collection of hastily concocted notes which may be relevant to development.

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