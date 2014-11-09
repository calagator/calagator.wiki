# Participants

- Shawna Scott (@shawnacscott)
- Natalie Blackburn (@nblackburn87)
- Tina Hinojosa
- Josh
- JJ
- Jonathan Hinkle (@hynkle)
- Benjamin
- Eli
- Guy
- Jennifer

# Work

Issue [#222](https://github.com/calagator/calagator/issues/222), serving from a subdirectory. Josh and Benjamin.  They think they've finished the necessary changes, but are trying to figure out how to write a test for it.

Issue [#209](https://github.com/calagator/calagator/issues/209), adding seed data so that new developers don't start out with no sample data.  Shawna.  Didn't quite finish it, as some questions on design arose.  Will continue working on it between the scheduled code sprints.

Issue [#190](https://github.com/calagator/calagator/issues/190), adding ability to search by partial words. JJ and Jonathan. [Some (passing) tests](https://github.com/calagator/calagator/blob/73179e5da704442ab0515ce202e4ce9ae6ff849e/spec/models/event_search_spec.rb#L11-L21) already existed that indicated that this would work, but were not testing exactly what they thought they were due to Solr's tokenizer.  Still in progress.

Natalie wrote some tests for Event creation, editing, etc.  She's partway through doing a similar thing for Venues.

Eli worked on familiarizing himself with the duplicate venue UI and making it discoverable.

Tina fixed the white bubble bug, where resizing the screen narrow caused the active link to be styled as a white rounded rectangle with no visible text. 

# New Issues

[#230](https://github.com/calagator/calagator/issues/230), on the relevance of venue tags (like `upcoming:venue=9175`).

[#231](https://github.com/calagator/calagator/issues/231), on migrating from using RSpec's `should` syntax to the preferred `expect` syntax.

# Next Time

We decided the next code sprint will be Saturday, December 6, 2014.