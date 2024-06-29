There are three kinds of tests that run with `make test`:

* Integration (service-level, database-backed)
* Controller (web interface)
* Unit (models, functions)

All of these can run individually, to save time - see the [Makefile](https://github.com/papito/altitude/blob/trunk/Makefile) for actual commands.

Each test can run individually if it's tagged as **Focused**, as in:

```Scala
test("Upload with multiple files", Focused) {
  ...
}
```

## Integration tests

Bundled in AllIntegrationTestSuites.

## Controller tests

Bundled in AllControllerTestSuites.

## Unit tests

Bundled in AllUnitTestSuites.