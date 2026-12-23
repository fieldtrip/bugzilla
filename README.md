# FieldTrip Bugzilla archive

This repository contains a static archive of the former FieldTrip Bugzilla issue tracker.

FieldTrip used a locally hosted Bugzilla instance (from around 2009) for bug reports and follow-up discussion between users and developers. Around 2016, issue tracking moved to GitHub. The Bugzilla server stayed online until 2024, when it was retired for resource and security reasons.

The archived bugs are published as a static Jekyll site, with legacy Bugzilla URLs redirected by Apache rules in [`.htaccess`](.htaccess).

## Repository layout

- [`bug/`](/bug): per-bug landing pages (`1.md`, `2.md`, ...) that render data from `_data/bug`
- [`_data/bug/*.yml`](_data/bug): one YAML file per bug (exported Bugzilla data)
- [`_includes/`](/_includes) and [`_layouts/`](/_layouts): templates for bug pages and index/filter pages
- [`status/`](/status), [`resolution/`](/resolution), [`component/`](/component), etc.: pre-generated filter pages

## Build locally

```bash
bundle config set path '.bundle'
bundle install
bundle exec jekyll serve --incremental --livereload
```

The generated site is written to [`_site/`](/_site) when building with `bundle exec jekyll build`.

## How this archive was created

The original Bugzilla bugs were exported as XML, then converted to YAML for Jekyll:

```bash
for i in {1..3476}; do
  wget "http://bugzilla.fieldtriptoolbox.org/show_bug.cgi?ctype=xml&id=$i" -O xml/$i.xml
done

for i in {1..3476}; do
  yq -o yaml xml/$i.xml > _data/bug/$i.yml
done
```

Some reports included base64-encoded attachments, which made the YAML files very large. [`_scripts/strip.sh`](/_scripts/strip.sh) extracts attachment records into separate `*-attachment*.yml` files and replaces the embedded attachment payload in the main bug YAML with `REMOVED`.

```bash
for i in {1..3476}; do
  _scripts/strip.sh _data/bug/$i.yml
done
```

Only the main `*.yml` bug files are kept in this repository; extracted attachment payloads were stored outside Git.
