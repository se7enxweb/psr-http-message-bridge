CHANGELOG
=========

* 1.2.2 (2027-01-02)

  Security release of se7enxweb/psr-http-message-bridge, which replaces symfony/psr-http-message-bridge on the 1.2 line.
  Symfony fixed these issues in 6.4.53, 7.4.27, 8.1.15 and 8.2.2 only; the fixes are backported here, with their tests.

  * CVE-2026-149647 (GHSA-2gcx-4v3c-p5jr): `HttpFoundationFactory` builds the query string from the query params when the
    two differ, so that a `#` in the query string no longer lets a client bypass `UriSigner` or poison `HttpCache`.
  * CVE-2026-149648 (GHSA-r463-gxvq-f2vj): header names with an underscore are ignored, as web servers do, so that they
    cannot stand in for others such as `X-Forwarded-For`; their copies in the `HTTP_*`, `CONTENT_TYPE` and
    `CONTENT_LENGTH` server parameters are removed too.
  * `DiactorosFactory` encodes a `#` of the query string as `%23` in the URI.
  * The tests run on PHP 7.1 to 8.6.

* 1.1.0 (2018-08-30)

  * Added support for creating PSR-7 messages using PSR-17 factories

* 1.0.2 (2017-12-19)

  * Fixed request target in PSR7 Request (mtibben)

* 1.0.1 (2017-12-04)

  * Added support for Symfony 4 (dunglas)

* 1.0.0 (2016-09-14)

  * Initial release
