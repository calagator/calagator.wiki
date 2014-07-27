Survey of Ideas on Duplicate Prevention

**Labels:**Phase-Design,duplicates,import

# Introduction

Summarizes (through June 6 2008) discussions, issues, other ideas about identifying, preventing, and squashing duplicate events and venues.

# Details

## Specific suggestions

-   **Ignore source\_id**. *I.e.* if all other fields are identical, it's a duplicate. Either (a) don't import it, or (b) for events only, import and mark as a duplicate.

-   **Use the source's UID**. Add a column to each table to store uid\_from\_source. When importing new objects, compare the new object's uid\_from\_source to those already stored. If identical, don't import. (Or possibly don't import if the stored object was updated after the new object was updated.) This solves the problem of re-importing venues from the same platform, e.g., multiple Cube Spaces from Upcoming. See [De-duping imports](http://groups.google.com/group/pdx-tech-calendar/browse_thread/thread/86545fe76b3ceb75/3321d1e96d22f519?lnk=gst&q=duplicate#3321d1e96d22f519)

-   **Simplify fields**. Simplify fields before saving. When importing, simplify the new object before duplicate checking. Examples: strip leading and trailing spaces, strip html from most fields. See Issue93; Issue126; cf. [De-duping events/venues](http://groups.google.com/group/pdx-tech-calendar/browse_thread/thread/8509ba75f44bb8ec/077d5806acd47eea?lnk=gst&q=duplicate#077d5806acd47eea)

-   **Use Google's canonical address to detect duplicate venues**. See Issue9.

-   **Normalize fields**. See [De-duping events/venues](http://groups.google.com/group/pdx-tech-calendar/browse_thread/thread/8509ba75f44bb8ec/077d5806acd47eea?lnk=gst&q=duplicate#077d5806acd47eea)

-   **Fuzzy matching with Levenshtein distance**. See [RailsConf code drive](http://groups.google.com/group/pdx-tech-calendar/browse_thread/thread/e197c05cc1cf3d2f/b6eeb5e88deb6e4f?lnk=gst&q=duplicates#b6eeb5e88deb6e4f)

-   **Flag potential duplicates for gardening**.

-   **"Fingerprint" stored objects**. See EventDuplication

## Other Discussion

-   [Update for 1/19 discussion](http://groups.google.com/group/pdx-tech-calendar/browse_thread/thread/f86ce32db7afd759/0bcf420b44adad9e?lnk=gst&q=duplicates#0bcf420b44adad9e)

-   **NotifyingUserOfDuplicates** (Outline of screens to notify user about importing duplicates).


INITIAL REVIEW NEEDED
