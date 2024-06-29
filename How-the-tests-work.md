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

What we do is a total hack and, again, it has to do with the fact that the server is a completely standalone process - it needs to know who is logged in during most requests, normally handled with Scentry.

### Solution:
# Unit tests

Bundled in AllUnitTestSuites.

# Code questions

## Why are all tests annotated with @DoNotDiscover?