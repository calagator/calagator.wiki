Getting SQLite to play nicely with rake db:migrate

**Labels:**Phase-Implementation

# Introduction

Migrations failing on ALTER TABLE statements? Look here!

# Details

It might be helpful to make sure you have the latest SQLite 3, although we have not verified that this makes a difference. (Sam tried upgrading this first, but that alone did not solve the problem.)

The culprit: you likely have a version of the sqlite3-ruby gem that was installed without SWIG support.

The solution:

-   Download SWIG: http://www.swig.org/download.html
-   gem uninstall sqlite3-ruby
-   Install swig (expand the tarball, configure, make, make install)
-   gem install sqlite3-ruby


INITIAL REVIEW NEEDED
