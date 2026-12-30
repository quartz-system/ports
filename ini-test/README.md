# inih r58

[Ben Hoyt’s inih](https://github.com/benhoyt/inih/tree/r58) provides the parser, Meson project, test and expected transcript. The pinned source includes LICENSE.txt (BSD-3-Clause).

The local 01-quartz.patch enables the C-only configuration, disables distribution installation and selects the 20-byte line limit used by upstream tests/unittest.sh. It adds a terminal grant and a target for tests/unittest_string.c. The parser and test code are unchanged. This is a Quartz packaging change with no upstream submission.

Run `../recipes/check --upstream` from the ports checkout. Both hosts must match tests/baseline_string.txt byte for byte.
