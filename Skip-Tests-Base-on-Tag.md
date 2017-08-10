give option to user to skip certain tests base on tags. (revised base on PR #114 )

For example, running the following command to build the driver will skip tests that are tagged as `slow`:
```
mvn clean install -Pbuild42 -DskipTestTag=slow
```

If `-DskipTestTag` is not provided in the command, all tests will be executed.

***Will need to update ReadMe after next release.***