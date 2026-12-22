# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- The published nginx base versions and the version that gets the rolling
  `:d8` / `:d8-rootless` tags are listed in `nginx-versions.json` instead of
  the workflow.
- `NGINX_FORBIDDEN_LOCATIONS_EXIT_CODE` defaults to `403` instead of `200`.

### Removed

- **Breaking:** The `1.25.1`, `1.25.3`, `1.30.2`, `1.30.3` and `1.30.7`
  `alpine-slim` base versions are no longer built. Tags already published are
  not deleted.

### Added

- Optional redirect (`301`) of a request path containing encoded newlines
  (`%0A`, `%0D`) to the same URL without them, keeping host, port and query
  string, through `NGINX_URI_NEWLINE_REDIRECT` (default `0`).
- Security response headers (`Referrer-Policy`, `Permissions-Policy`,
  `Cross-Origin-Opener-Policy`, `Cross-Origin-Embedder-Policy` and
  `Cross-Origin-Resource-Policy`) through `NGINX_SECURITY_HEADERS_ENABLE`
  (default `0`), with one `*_VALUE` variable per header to tune or skip
  single headers.
- Drupal settings files (`sites/<site>/settings.php` and
  `sites/<site>/settings.local.php`) to the forbidden locations, alongside the
  existing `/core/install.php` and `/update.php` blocks. Without this, the
  generic PHP location passed `settings.php` to FastCGI and returned a `500`
  instead of forbidding it. The response code follows
  `NGINX_FORBIDDEN_LOCATIONS_EXIT_CODE`.

- New `1.30.3-alpine-slim` nginx base image.
- Configurable `map` hash sizing through `NGINX_MAP_HASH_MAX_SIZE` (default
  `4096`) and `NGINX_MAP_HASH_BUCKET_SIZE` (default `512`). The new
  `map_hash_max_size` default fixes the `could not build optimal map_hash`
  startup warning.
- Configurable client header buffers through `NGINX_CLIENT_HEADER_BUFFER_SIZE`
  (default `1k`) and `NGINX_LARGE_CLIENT_HEADER_BUFFERS` (default `4 8k`), to
  raise the header/cookie size limit when clients send oversized `Cookie`
  headers (`400 Request Header Or Cookie Too Large`).
- New `1.30.2-alpine-slim` nginx base image. Earlier `alpine-slim` versions
  (`1.25.1`, `1.25.3`, `1.25.5`, `1.26.0`) are also published.
- Basic authentication support through the `NGINX_BASIC_AUTH_USER`,
  `NGINX_BASIC_AUTH_PASS`, `NGINX_BASIC_AUTH_REALM` and `NGINX_BASIC_AUTH_FILE`
  environment variables, with `NGINX_BASIC_AUTH_EXCLUDE_LOCATIONS` and
  `NGINX_BASIC_AUTH_EXCLUDE_REQUEST_URIS` to exempt specific paths (for example
  a health-check probe). `OPTIONS` requests are never challenged.
- CORS support through `NGINX_CORS_ENABLED`, with optional `NGINX_CORS_DOMAINS`
  to restrict CORS to a list of allowed origins.
- Forbidden locations that deny access to `composer.json`/`composer.lock` and
  `package.json`/`package-lock.json`, with a configurable response code via
  `NGINX_FORBIDDEN_LOCATIONS_EXIT_CODE`. They are activated automatically when
  `ENV` is not local.
- `Content-Security-Policy` header support through the `NGINX_CSP_HEADER`
  environment variable.
- Object storage (s3fs) asset streaming and the lazy assets aggregator
  introduced in Drupal 10.1, through `NGINX_ASSETS_STREAM_OVER_S3`,
  `NGINX_OSB_ASSETS_PATH` and `DRUPAL_ASSETS_FILES_PATH`.
- `NGINX_OSB_RESOLVER_ENFORCE_IPV6_OFF` to enforce `ipv6=off` on the object
  storage resolver.
- HTTPS redirect support through `NGINX_HTTPSREDIRECT`, honouring the original
  protocol from the `X-Forwarded-Proto` header.
- Configurable request body size through `NGINX_CLIENT_MAX_BODY_SIZE`
  (default `200M`).
- Configurable gzip compression through `NGINX_GZIP_ENABLE`.
- Configurable catch-all server return code through `NGINX_CATCHALL_RETURN_CODE`.
- `DRUPAL_PUBLIC_FILES_PATH` and `NGINX_CACHE_CONTROL_HEADER` to control the
  public files location and its caching policy.
- The forwarded `User-Agent` is now passed to PHP-FPM in the fastcgi parameters.
- The `robots.txt` route can be overridden by PHP code.
- Rootless image flavour, published with the `-rootless` tag suffix.

### Changed

- The default base image is now `1.30.9-alpine-slim`. nginx versions older than
  `1.25.1` are no longer built.
- Structured logging is configured across all server definitions, and the log
  format includes the `X-Forwarded-For` value.
- The CI workflow was modernized: GitHub Actions were upgraded, the QEMU
  emulated build was replaced with native `amd64` and `arm64` runners that push
  per-architecture digests merged into a final manifest, the version list is
  sourced from a single `NGINX_TAGS` variable, GitHub Actions layer caching was
  added, and the workflow declares least-privilege `permissions`.

### Fixed

- With `NGINX_ASSETS_STREAM_OVER_S3=1`, the locale JavaScript translation files
  (`languages/*.js`) are served from the assets path in the bucket, then from
  the public path, then by Drupal.
- Rootless image failing to start because newer nginx base images moved the pid
  directive to `/run/nginx.pid`; the pid rewrite now matches it regardless of
  path.
- The rolling `:d8` / `:d8-rootless` tags, which were gated on a base version
  absent from the build matrix and therefore never published.
- Intermittent stalled FastCGI requests on nginx >= 1.29.7 (including the
  default `1.30.2` base). nginx 1.29.7 enabled upstream `keepalive` by default,
  which combined with the template's `fastcgi_keep_conn on` and an untuned
  `upstream php` block made nginx reuse FastCGI connections PHP-FPM had already
  closed, hanging requests until `fastcgi_read_timeout`. `fastcgi_keep_conn` is
  now set to `off`, restoring the per-request connection behaviour that held on
  nginx < 1.29.7.

### Security

- Updated the nginx base image to `1.30.9-alpine-slim`, which fixes the
  December 2026 nginx vulnerabilities CVE-2026-132779, CVE-2026-137663,
  CVE-2026-141128, CVE-2026-141132, CVE-2026-141133, CVE-2026-141135 and
  CVE-2026-141138.
- Updated the nginx base image to `1.30.7-alpine-slim`, which fixes the
  November 2026 nginx vulnerabilities, including the HTTP/2 flaws
  CVE-2026-123007 and CVE-2026-123633.
- Restored a restrictive `.well-known` handling that serves only `.txt` files
  and denies PHP execution, preventing source code leakage.

---

The dated sections below were not maintained for a long period. They are kept
for historical reference; all changes made since are collected under the
`[Unreleased]` section above.

## 2022-12-14

### Added

- Added the ability to enable HSTS in custom server fragments configurations, to enable it you will need to add in the server definition the `#hstsheader` annotation

## 2022-12-12

### Added

- Added HSTS header in the server definition `catch-all-server.conf` and `from-to-www.conf`, if enabled it will automatically add the header in the following servers:

  - default.conf
  - subfolder.conf
  - catch-all-server.conf
  - from-to-www.conf

## 2022-09-19

### Added

- Add the support in the `redirects.map` file to use `$host$request_uri` as key (left-side) to manage multiple domains on the same nginx instance.
- Add the new `1.23.1-alpine` image.

## 2022-05-03

### Added

- New `NGINX_HSTS_MAX_AGE`, `NGINX_HSTS_INCLUDE_SUBDOMAINS`, `NGINX_HSTS_PRELOAD` environment variables to control the `Strict-Transport-Security` header. By default the HSTS header is disabled.

## 2022-04-28

### Changed

- The `NGINX_HIDE_DRUPAL_HEADERS` environment variable to hide the drupal information from the response headers is active by default.

## 2022-04-27

### Added

- New Nginx `1.21.6` version available.

## 2021-10-25

### Added

- New `NGINX_HIDE_DRUPAL_HEADERS` environment variable to hide the drupal information from the response headers (default: the headers are visible)
- New `NGINX_HIDE_SENSITIVE_HEADERS` environment variable to hide all the sensitive information from the response headers (default: the headers will be removed)

## 2022-02-03

### Added

- New `HIDE_GOOGLE_GCS_HEADERS` environment variable to hide the google response headers coming from the google object storage bucket (default: the headers are hidden)

## 2022-04-12

### Added

- New `NGINX_XFRAME_OPTION_ENABLE` environment variable to enable X-Frame Options header to indicate whether or not a browser should be allowed to render a page in a frame, iframe, embed, object (default: the header is enabled with "SAMEORIGIN" value)

- New `NGINX_XFRAME_OPTION_VALUE` environment variable to assign a specific value to the X-Frame Options header . Possible values: SAMEORIGIN , DENY. Default: SAMEORIGIN
