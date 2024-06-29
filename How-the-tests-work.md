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

Bundled in AllIntegrationTestSuites.

The bundles run **twice** - for Sqlite and Postgres

# Controller tests

Bundled in AllControllerTestSuites.

These are particularly tricky as an application is spun up against which the test web requests are made. This is different from, say Python/Flask where a controller can be tested in-process.

The test app _runs in a different process_ so there is no in-process state that we can use here. In a regular integration test we have a DB connection that we control, committing or rolling it back if needed, but with a separate server process, all of that is out the window. _This is why controller tests need the database re-initialized before each test_.

With controller tests, the test harness can set up the context with `TestContext`, and then after each web request we can use the usual `services` to inspect the state of the database - the server process is separate but the database is the same.

These tests run once against Postgres, so it's critical that **the default test configuration for the server is Postgres**. If the the tests are Postgres and the test server starts under Sqlite, you will get weird errors. Should these run under each DB? Probably, but the configuration setup needs to be reworked completely.

## Auth with controller tests

This is tricky because we cannot use Mockito with a separate server process - our test thread cannot control that version of the code. What now? Do we log in a user for each request? That sounds cumbersome.

The solution is to use a custom Scentry strategy - `TestRememberMeStrategy` (it's wired in the Altitude app during init but only in TEST). The strategy reads a special test-only header which passes the user id, which the calling test should create via `testContext`. Any test that requires a logged-in user should have that header set using the `getUserSessionHeader` helper available in all web-based tests.

# Unit tests

Bundled in AllUnitTestSuites.

# Miscellaneous 

## Why are all tests annotated with @DoNotDiscover?

Since we run the test suites via bundles, the tests themselves should not be visible to the test runner. Otherwise, the tests will run twice - separately and via a bundle they are in.

## Why do tests create a top-level database connection?

This prevents the service code from committing transactions (because the TX manager sees a connection and assumes it's within a nested transaction block).

This simplifies as-you-go data checks if we are within one big transaction and avoids unlikely but possible race conditions.

In addition, more advanced tricks are possible, such as savepoints, which **are** used. We can rollback an existing transaction and undo previous actions within a single test. This would not be possible if we let the "live" code manage commits.