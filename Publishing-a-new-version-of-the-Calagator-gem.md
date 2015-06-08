Want to release a new version of the [calagator gem](https://rubygems.org/gems/calagator) to [rubygems.org](https://rubygems.org)? Here's what you need to know:

### Check Things Over

First, ensure that the code you're planning to release actually works. Any code that we release should be passing [Travis builds](http://travis-ci.org/calagator/calagator) and not include any untested changes.

You should be able to run `gem build calagator.gemspec` without issue. Some warnings, in the form of `WARNING:  pessimistic dependency on geokit (~> 1.9.0) may be overly strict` are expected.

### Determine the Next Version

Before you can release a new version, you have to figure out what version number to use. To make this easy and consistany, Calagator uses [semantic versioning](http://semver.org) for its releases:

> Given a version number MAJOR.MINOR.PATCH, increment the:
> 
> 1. MAJOR version when you make incompatible API changes,
> 2. MINOR version when you add functionality in a backwards-compatible manner, and
> 3. PATCH version when you make backwards-compatible bug fixes.
> 
> Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

Review the changes since the last release and determine if you need to bump the MAJOR, MINOR, or PATCH version.

### Update the CHANGELOG

Edit [CHANGES.md](https://github.com/calagator/calagator/blob/master/CHANGES.md) to include a summary of changes since the last release. Commit these changes.

### Bump the Version

* For PATCH releases: `gem bump`
* For MINOR releases: `gem bump --minor`
* For MAJOR releases: `gem bump --major`

If you're an owner on the [RubyGems page](https://rubygems.org/gems/calagator), you'll be able to push a release. Otherwise, push all the changes you've made so far to a branch on your fork and open a PR requesting a relase.

### Release the Calagator!

_This step requires you to be an owner of the Calagator project on rubygems.org._

Once everything's ready, run `gem release --tag` to build the gem and publish it to rubygems.org. It will also add and push a git tag to our GitHub repoisitory.

### Create a GitHub Release

Visit the [releases page](https://github.com/calagator/calagator/releases) on GitHub and draft a new release for the new tag. You should be able to copy the release notes over from CHANGES.md directly. 

---

_Note:_ The `bump` and `release` commands are added to `gem` by the the [gem-release](https://github.com/svenfuchs/gem-release) plugin. It's a development dependency of Calagator, so you should have it if you've run `bundle install`.