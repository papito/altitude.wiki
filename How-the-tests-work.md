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

# Integration tests

Bundled in `AllIntegrationTestSuites`.

The bundles run **twice** - for Sqlite and Postgres

# Controller tests and the forced Postgres config

Bundled in `AllControllerTestSuites`.

**Controller tests run with the suite and the embedded Jetty app instance in Postgres mode**. 

Controller tests are very challenging as it involves Scalatra test framework spinning up an embedded jetty and its own servlet context before our tests even initialize. This calls for different setup/teardown patterns compared to service-level tests (the database needs to be reset before every test, for example). 

The problem is with the embedded Jetty starting an app instance before we get to set up our code. While we can tell an integration test which DB engine to use, the separate servlet context grabs the default and runs with it. All of that compounds to making controller tests run under both DB engines within one `sbt test` command a pretty gnarly task, so the solution is to force the controller test bundle run once - under Postgres. 

1. On the server end, we set the default to Postgres for the database in [test reference.conf](https://github.com/papito/altitude/blob/trunk/src/test/resources/reference.conf). This takes care of the embedded Jetty process.

2. The test bundle itself uses the [db engine override](https://github.com/papito/altitude/blob/trunk/src/test/scala/software/altitude/test/core/suites/ControllerSuiteBundle.scala)

Making this work IS technically possible using Typescript Config ENV overrides and dark setup magic for the controller tests to work under both DBs, but it's a pretty big ask.

## Auth with controller tests

This is tricky because we cannot use Mockito with a separate server process - our test thread cannot control that version of the code. What now? Do we log in a user for each request? That sounds cumbersome.

The solution is to use a custom Scentry strategy - `TestRememberMeStrategy` (it's wired in the Altitude app during init but only in TEST). The strategy reads the user already set in the RequestContext. Where is the user coming from? The **web** controller base class reads special test-only headers that specify user and repository IDs, setting them in the request context if any of those are available.

# Unit tests

Bundled in `AllUnitTestSuites`.

# Miscellaneous 

## Why are all tests annotated with @DoNotDiscover?

Since we run the test suites via bundles, the tests themselves should not be visible to the test runner. Otherwise, the tests will run twice - separately and via a bundle they are in.

## Why do tests create a top-level database connection?

This prevents the service code from committing transactions (because the TX manager sees a connection and assumes it's within a nested transaction block).

This simplifies as-you-go data checks if we are within one big transaction and avoids unlikely but possible race conditions.

In addition, more advanced tricks are possible, such as savepoints, which **are** used. We can rollback an existing transaction and undo previous actions within a single test. This would not be possible if we let the "live" code manage commits.