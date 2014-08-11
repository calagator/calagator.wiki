## Participants
* Reid
* Shawna Scott
* Natalie Blackburn
* Maureen Dugan
* Mary Anne Thygesen
* Audrey Eschwright
* Micah
* Donald
* Michael
* Rob
* Bryan
* Don Park

# Topics
## UI
  PR submitted to merge mobile and desktop stylesheets. Mobile contents moved into media query. Footer explicit choice functionality is now broken. Type size changes committed. Now causing some issues. 

  Changed "Calagator" header to be correct text.
 
  Continued overarching discussion about direction for UI.

## Search
  Documentation on Solar setup for search. Discussion about testing (integration specific) for venue autocomplete in searching. Brings up new issues about deployment and speed (Travis).

  PR submitted for changing event ordering (previously date descending, artifact of event importing logic). 

  Created and fixed #187. Investigating narrowing search params so that it functions well. Failing test exists.
  
  Began working on search for word partials and phrases. Created ticket for this, #190.

## Refactoring
  Integration tests. Beginning with RSPEC/Capybara with Selenium. Need Poltergeist to make that work with Travis.
  
  Extracting various methods for cleanup.  

## Other
  More deletions for ticket #115 
  
  Added more Wiki context for various pages. Deleted some older pages that were no longer relevant.

## PR Reviews
  #115, Deleted Upcoming from various places. Should result in increased test coverage.
  
  #191, Documentation only PR.

  #189, Ascending order for event sorting. Currently failing Travis. Some test issues remain.

  #188, Merging mobile and desktop stylesheets. Remove print media option and wrap everything in a media query. Helper deleted, once tests referencing them go away this should pass Travis.

  #194, Narrowing search results for events. 

Discussed setting up a new sprint. Decided on Saturday, August 23, 2014 at Elemental.