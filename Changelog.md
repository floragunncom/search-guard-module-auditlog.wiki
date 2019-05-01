# Search Guard 2 and 5 are End of Life (EOL)

Search Guard 2 and 5 are [End of Life (EOL)](https://docs.search-guard.com/latest/eol-policy) and will no longer receive new features, bugfixes or security updates. Please update to Elasticsearch 6.7 or above.

This page is outdated. Please refer to the [Search Guard Documentation](https://docs.search-guard.com)

## Version 6 (02 JUL 17) - 5.3.3, 5.4.0, 5.4.1, 5.4.2, 5.4.3 and higher only
* Fix permission issue with the webhook auditlog

## Version 5 (02 JUL 17) - 5.3.3, 5.4.0, 5.4.1, 5.4.2, 5.4.3 and higher only
* [Filter log events for certain users #8 PR #12](https://github.com/floragunncom/search-guard-module-auditlog/issues/8) - by @kreotak
* [Write to date based indexes on ES #9](https://github.com/floragunncom/search-guard-module-auditlog/issues/9)

## Version 5 (28 MAY 17) - 2.4.x only
* [Filter log events for certain users #8 PR #12](https://github.com/floragunncom/search-guard-module-auditlog/issues/8) - by @kreotak
* [Write to date based indexes on ES #9](https://github.com/floragunncom/search-guard-module-auditlog/issues/9)

This version will be released for Search Guard 5 together with SG v13

## Version 4 (09 JAN 17)
* Add webhook integration in various format
* Add detailed request and query logging
* Fix timestamp mapping issue
* Make it easier to create a custom auditlog implementation

## Version 3 (11 NOV 16)
* Add support for dynamic loading of custom auditlog implementation
* Add support for Elasticsearch 5

## Version 2 (22 SEP 16)
* Fix dependency issue

## Version 1 (20 JUN 16)
* First version