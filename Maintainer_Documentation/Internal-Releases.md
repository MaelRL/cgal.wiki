Every day, at 9pm, Paris local time, which is either CET (winter) or
CEST (summer), a new internal release is created. The branch that is
tested by the internal release is not always the same.
The results of the test suites are posted on the
[test suite results](https://cgal.geometryfactory.com/CGAL/Members/testsuite/) page.

**Note that most of the test results are published the following day.**

## Summary

Internal releases are published every night. The day of week in the
following table indicates the day of the creation of the internal
release, and thus the beginning of CGAL test suite process. Usually you
have a look at the results **the following day**.


   Day      |  Tested branches
  ----------| ----------------
  Monday    |  `integration`
  Tuesday   |  `integration`
  Wednesday |  `integration`
  Thursday  |  `integration`
  Friday    |  `5.5.x-branch`
  Saturday  |  `5.6.x-branch`
  Sunday    |  `master`
  -------------------------------

**This page is unfortunately not always updated when the configuration
of the test suite is changed. Last change: 2023-07-28**. You can also have a look at [this `crontab` file][1] to see the real configuration of cron jobs.

[1]: https://github.com/CGAL/cgal/blob/master/Maintenance/infrastructure/cgal.geometryfactory.com/crontab
