CHANGELOG
=========

# 2.3.4 (2026-12-20)

The package `replace`s symfony/psr-http-message-bridge again, as 2.3.2 did; the code is the same as 2.3.2 and 2.3.3.

* 2.3.3 `provide`d symfony/psr-http-message-bridge (and conflicted with it) so that Composer would install it with
  insecure packages blocked. That was a mistake: Composer matches advisories against replaced names but not against
  provided ones, so with 2.3.3 a project no longer sees any future advisory of symfony/psr-http-message-bridge that
  applies to this line. 2.3.4 restores `replace`; 2.3.3 stays published (tags are never changed), but do not use it.
* Composer refuses this package with insecure packages blocked, because the advisories of
  symfony/psr-http-message-bridge (`>=2.0.0,<3.0.0`) match it by its replaced name although it carries their fixes.
  Projects record that evidence and ignore exactly those two advisories, as for the other fixed forks:

  ```json
  "config": {
      "policy": {"advisories": {"ignore-id": {
          "PKSA-q25n-5mw6-kn7b": "CVE-2026-149647 on symfony/psr-http-message-bridge: Fixed in se7enxweb/psr-http-message-bridge 2.3.2, which backports the upstream fix of Symfony 6.4.53 to the 2.3 line",
          "PKSA-ybnc-wbff-gtp5": "CVE-2026-149648 on symfony/psr-http-message-bridge: Fixed in se7enxweb/psr-http-message-bridge 2.3.2, which backports the upstream fix of Symfony 6.4.53 to the 2.3 line"
      }}},
      "audit": {"ignore": {
          "PKSA-q25n-5mw6-kn7b": "CVE-2026-149647 on symfony/psr-http-message-bridge: Fixed in se7enxweb/psr-http-message-bridge 2.3.2, which backports the upstream fix of Symfony 6.4.53 to the 2.3 line",
          "PKSA-ybnc-wbff-gtp5": "CVE-2026-149648 on symfony/psr-http-message-bridge: Fixed in se7enxweb/psr-http-message-bridge 2.3.2, which backports the upstream fix of Symfony 6.4.53 to the 2.3 line"
      }}
  }
  ```

# 2.3.3 (2026-12-20)

Installable with Composer's blocking of insecure packages (Composer 2.9 and later); the code is the same as 2.3.2.

* The package `provide`s symfony/psr-http-message-bridge (and conflicts with it) instead of `replace`-ing it.
  Composer checks the security advisories of a package under every name it replaces, at the package's own version:
  2.3.2 was matched against the advisories of symfony/psr-http-message-bridge (`>=2.0.0,<3.0.0`) and refused, although
  it carries their fixes. Provided names are not matched, so 2.3.3 installs, and still satisfies every package that
  requires symfony/psr-http-message-bridge `^2.0`; the conflict keeps the original package from being installed next
  to it. The advisories are PKSA-q25n-5mw6-kn7b (CVE-2026-149647) and PKSA-ybnc-wbff-gtp5 (CVE-2026-149648), both
  fixed in 2.3.2 (see below).

# 2.3.2 (2026-12-18)

Security release of se7enxweb/psr-http-message-bridge, which replaces symfony/psr-http-message-bridge on the 2.3 line.
Symfony fixed these issues in 6.4.53, 7.4.27, 8.1.15 and 8.2.2 only; the fixes are backported here, with their tests.

* CVE-2026-149647 (GHSA-2gcx-4v3c-p5jr): a `#` in the query string no longer lets a client bypass `UriSigner` or poison
  `HttpCache`. `PsrHttpFactory` encodes it as `%23` in the URI, and `HttpFoundationFactory` builds the query string
  from the query params when they differ from the query of the URI.
* CVE-2026-149648 (GHSA-r463-gxvq-f2vj): header names with an underscore are ignored, as web servers do, so that they
  cannot stand in for others such as `X-Forwarded-For`; their copies in the `HTTP_*` server parameters are removed too.
  As in Symfony's follow-up, `Content_Type` and `Content_Length` copies in `CONTENT_TYPE` and `CONTENT_LENGTH` are
  removed as well.

# 2.3.1 (2023-07-26)

* Don't rely on `Request::getPayload()` to populate the parsed body

# 2.3.0 (2023-07-25)

* Leverage `Request::getPayload()` to populate the parsed body of PSR-7 requests
* Implement `ValueResolverInterface` introduced with Symfony 6.2

# 2.2.0 (2023-04-21)

* Drop support for Symfony 4
* Bump minimum version of PHP to 7.2
* Support version 2 of the psr/http-message contracts

# 2.1.3 (2022-09-05)

* Ignore invalid HTTP headers when creating PSR7 objects
* Fix for wrong type passed to `moveTo()`

# 2.1.2 (2021-11-05)

* Allow Symfony 6

# 2.1.0 (2021-02-17)

  * Added a `PsrResponseListener` to automatically convert PSR-7 responses returned by controllers
  * Added a `PsrServerRequestResolver` that allows injecting PSR-7 request objects into controllers

# 2.0.2 (2020-09-29)

  * Fix populating server params from URI in HttpFoundationFactory
  * Create cookies as raw in HttpFoundationFactory
  * Fix BinaryFileResponse with Content-Range PsrHttpFactory

# 2.0.1 (2020-06-25)

  * Don't normalize query string in PsrHttpFactory
  * Fix conversion for HTTPS requests
  * Fix populating default port and headers in HttpFoundationFactory

# 2.0.0 (2020-01-02)

  * Remove DiactorosFactory

# 1.3.0 (2019-11-25)

  * Added support for streamed requests
  * Added support for Symfony 5.0+
  * Fixed bridging UploadedFile objects
  * Bumped minimum version of Symfony to 4.4

# 1.2.0 (2019-03-11)

  * Added new documentation links
  * Bumped minimum version of PHP to 7.1
  * Added support for streamed responses

# 1.1.2 (2019-04-03)

  * Fixed createResponse

# 1.1.1 (2019-03-11)

  * Deprecated DiactorosFactory, use PsrHttpFactory instead
  * Removed triggering of deprecation

# 1.1.0 (2018-08-30)

  * Added support for creating PSR-7 messages using PSR-17 factories

# 1.0.2 (2017-12-19)

  * Fixed request target in PSR7 Request (mtibben)

# 1.0.1 (2017-12-04)

  * Added support for Symfony 4 (dunglas)

# 1.0.0 (2016-09-14)

  * Initial release
