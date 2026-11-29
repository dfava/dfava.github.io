# dfava.github.io

- [helpful for setting up ruby on the Mac](https://stackoverflow.com/questions/51126403/you-dont-have-write-permissions-for-the-library-ruby-gems-2-3-0-directory-ma)
- [instructions for running jekyll locally](https://jekyllrb.com/docs/#instructions)

```
bundle add webrick   // If running ruby 3 or greater
bundle install
bundle exec jekyll serve
```

On Ubuntu, install Ruby's development headers and a compiler first. Gems with
native extensions need these to build:

```
sudo apt install ruby-dev build-essential
```

Then, if `bundle install` fails because Bundler cannot write to the system gem
directory (for example, `/var/lib/gems`), install the gems in the project
instead:

```
BUNDLE_PATH=vendor/bundle bundle install
```

When serving the site on Linux with gems installed in `vendor/bundle`, set the
same path for the Jekyll command:

```
BUNDLE_PATH=vendor/bundle bundle exec jekyll serve
```

The system gem directory permission issue has not occurred on macOS. The Ruby
development headers step is specific to this Ubuntu setup, where the headers
were missing.
