# Changelog

## 2.9.0

* Upgrade Gemstash from 2.8.2 to 2.9.0 for security fixes, including an
  unauthenticated remote code execution (GHSA-27cp-f4p8-8qwv), an SSRF and open
  redirect (GHSA-xfw4-3v4j-82mr), and the private dependencies API ignoring
  `protected_fetch` (GHSA-7frx-567x-v3r6).
* Upgrade rack from 3.2.8 to 3.2.9 for security fixes.
* Set `ignore_gemfile_source: true`, so Gemstash ignores the
  `X-Gemfile-Source` header and always uses `rubygems_url` for public gems.
* Gemstash now refuses upstream sources other than `rubygems_url` unless they
  are listed in `:allowed_upstreams`. This image only uses `rubygems_url`, so no
  configuration change is needed.

## 2.8.2-1

* Upgrade Ruby from 3.4.12 to 3.4.13.
* Upgrade rack from 3.2.7 to 3.2.8, activesupport from 8.1.4 to 8.1.4.1 and
  sqlite3 from 2.10.1 to 2.10.2 for security fixes.

## 2.8.2

* Upgrade Ruby from 2.6.3 to 3.4.12.
* Upgrade Gemstash from 2.0.0 to 2.8.2, which adds a database migration for
  authorization names.
* Upgrade all gem dependencies, including puma 7, sinatra 4, rack 3 and pg 1.
* Build and publish multi-arch (`linux/amd64`, `linux/arm64`) images to Docker
  Hub from GitHub Actions when a tag is pushed.

## 1.4.1

* Bump puma from 3.12.1 to 3.12.6.
* Bump rack from 2.0.7 to 2.2.3.
* Bump activesupport from 5.2.3 to 5.2.4.4.

## 1.4.0

* Always specify the config file in the command and always run as gemstash user.

## 1.3.0

* Add `GEMSTASH_PROTECTED_FETCH` configuration option to enable protected
  fetches which is disabled by default.

## 1.2.0

* Upgrade Ruby to v2.6.3.
* Upgrade Gemstash to v2.0.0.

## 1.1.0

### 2018-02-23

* Upgrade to Ruby 2.5.0.
* Default `:puma_threads` to 16 if not specified by the `GEMSTASH_PUMA_THREADS` environment variable.

### 2017-08-10

* Package gemstash v1.1.0.
* Install system libraries for all database drivers i.e. postgresql, mysql2.
* Define Ruby dependencies via `Gemfile.lock`.
* Run gemstash as `gemstash` user instead of `root`.
* Add dynamic configuration with MySQL, PostgreSQL and SQLite support.
