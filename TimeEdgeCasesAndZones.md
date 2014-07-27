Edge cases of time; time zones in Ruby and ROR

# Contents

[Introduction](#Introduction)

[Details](#Details)

[Time Edge Cases](#Time_Edge_Cases)

[Edge S to D](#Edge_S_to_D)

-   [Edge S to D in Ruby](#Edge_S_to_D_in_Ruby)

[Edge D to S](#Edge_D_to_S)

-   [Edge D to S in Ruby](#Edge_D_to_S_in_Ruby)

[Calagator](#Calagator)

-   [Duration vs end\_time](#Duration_vs_end_time)

[Ruby and Rails](#Ruby_and_Rails)

-   [Ruby Time Class](#Ruby_Time_Class)
-   [Ruby Date Time Class](#Ruby_Date_Time_Class)
-   [Ruby TZinfo gem](#Ruby_TZinfo_gem)
-   [Rails Active Support Time With Zone](#Rails_Active_Support_Time_With_Zone)

# Introduction

Discusses the time edge cases (relating to daylight/standard time changes); handling of time zones in Ruby and Ruby on Rails. (This is mostly for my own benefit, as others are likely to be acquainted with most of this.)

# Details

## Time Edge Cases

There are two time edge cases. These are nicely illustrated at http://mad.ly/2008/04/03/time-zone-visualizations/

The cases exist (if and) when time changes from standard (S) to daylight (D) and when it changes back.

For instance in Portland OR, time switched from S to D on March 9, 2008. Time will switch from D to S on November 2, 2008.

### Edge S to D

At the instant that would be 0200 S, clocks were moved ahead to 0300 D. The problem is that there is no valid time (either S or D) \>= 0200 AND < 0300.

#### Edge S to D in Ruby

Ruby handles this without creating an exception, but the handling is imperfect. If you give Ruby an invalid time on this day (\>= 0200 AND < 0300) Ruby arbitrarily converts it to a time between 0100 and 0200 S. For example, March 9, 2008, 2:15 PST is not a valid time.

~~~~ {.prettyprint}
> spring_invalid_time = Time.local(2008, 3, 9, 2, 15)  
=> Sun Mar 09 01:15:00 -0800 2008
> spring_invalid_time.zone 
=> "Pacific Standard Time"
~~~~

### Edge D to S

At the instant that would be 0200 D, clocks will be moved back to 0100 S. The problem is that (unless S or D is specified), times \>=0100 AND < 0200 are ambiguous -- they could be either S or D.

#### Edge D to S in Ruby

Ruby likewise handles this without creating an exception, but the handling is imperfect. If you give Ruby an ambiguous time on this day (\>= 0200 AND < 0300) Ruby assumes you mean S. For example, on November 11, 2008, times between 0100 and 0200 can be either PDT or PST, but Ruby handles them all as PST:

~~~~ {.prettyprint}
> fall_ambiguous_time = Time.local(2008, 11, 2, 1, 15)  => Sun Nov 02 01:15:00 -0800 2008
> fall_ambiguous_time.zone => "Pacific Standard Time"
~~~~

Thus to give Ruby a time equal to between 0100 Daylight and 0200 Daylight, local time, you must resort to something else. For example, this could include specifying the zone, or using UTC.

## Calagator

Calagator time inputs currently have exactly the same vulnerabilities (as of r918). For instance, (1) if you create an event starting March 9 at 02:15, it will be turned into 01:15 Standard time; (2) if you create an event starting November 2 at 01:15, Calagator assume that this is 01:15 standard time -- it's impossible to enter a time on November 2 between 01:00 and 02:00 Daylight time.

### Duration vs end\_time

We currently store start\_time and duration, as opposed to start\_time and end\_time. But we don't ask the user for duration: it's calculated from the End Time that the user supplies to the form.

If we asked the user for duration, we could handle the the edge cases better. But once you've calculated the end\_time, I'm not understanding why it makes any difference (for the edge cases) whether you store end\_time or duration. All times are stored as UTC, which does not use daylight/standard. UTC unambiguously converts to local time. They are then displayed in local time.

(By local time, I mean the server's local time. If we want to get or display times in the user's local time, then we need to track that also.)

## Ruby and Rails

### Ruby Time Class

Stored internally as the fractional number of seconds since the epoch (Jan 1 1970). "It is a thin layer over the system date and time functionality provided by the operating system." Flanagan & Matsumoto, *The Ruby Programming Language* at 325 (1st ed. 2008). Some operating systems can have negative systems, and thus represent Times before the epoch. Some operating systems on or after January 19, 2038.

Times that display the same may be unequal because of small microsecond differences. Can represent time in one of two zones: (1) UTC, (2) the server's local zone. Time is aware of both zones and whether the zone uses daylight time. Time uses simplifying interpretations in the edge cases. It always returns a valid time, even if given an invalid time or an ambiguous time.

Invalid time arbitrarily interpreted as valid standard time:

~~~~ {.prettyprint}
> spring_invalid_time = Time.local(2008, 3, 9, 2, 15)  
=> Sun Mar 09 01:15:00 -0800 2008
> spring_invalid_time.zone 
=> "Pacific Standard Time"
~~~~

Ambiguous time arbitrarily interpreted as standard time.

~~~~ {.prettyprint}
> fall_ambiguous_time = Time.local(2008, 11, 2, 1, 15)  => Sun Nov 02 01:15:00 -0800 2008
> fall_ambiguous_time.zone => "Pacific Standard Time"
~~~~

Another with this class is that setting the ENV['TZ'] variable supposedly doesn't work in Windows, so you can't change the server's local time zone. The [TZinfo](http://tzinfo.rubyforge.org/doc/) gem was developed to deal with these problems. See http://article.gmane.org/gmane.comp.lang.ruby.rails/93924/match=75790

### Ruby Date Time Class

Stored internally as the fractional number of days since 4712 BCE. Is aware of time zone offset, but not of daylight time. See http://www.ruby-doc.org/stdlib/libdoc/date/rdoc/classes/DateTime.html

### Ruby TZinfo gem

This includes a [TimeZone](http://tzinfo.rubyforge.org/doc/classes/TZInfo/Timezone.html) class that handles Daylight time and can be dropped in as a replacement for the Ruby class of the same name. One must install both the tzino gem and the tzinfo\_timezone plug in. Correctly handles all edge cases, including complaining about ambiguous or invalid times. See http://article.gmane.org/gmane.comp.lang.ruby.rails/93924/match=75790

~~~~ {.prettyprint}
irb(main):005:0> TZInfo::Timezone.get('US/Pacific').local_to_utc(DateTime.new(2008, 3, 9, 2, 15))
TZInfo::PeriodNotFound: TZInfo::PeriodNotFound
~~~~

~~~~ {.prettyprint}
irb(main):002:0> TZInfo::Timezone.get('US/Pacific').local_to_utc(DateTime.new(2008, 11, 2, 1, 30))
TZInfo::AmbiguousTime: DateTime: 2008-11-02T01:30:00+00:00 is an ambiguous local time.
~~~~

But it runs very slowly:

> "TZInfo (version 0.3.1 on Ruby 1.8.5) is about 9 times slower than libc converting from UTC to local and about 7 times slower converting from local to UTC"

See http://www.ruby-forum.com/topic/79431

### Rails Active Support Time With Zone

Rails [ActiveSupport::TimeWithZone](http://api.rubyonrails.org/classes/ActiveSupport/TimeWithZone.html) is a custom implementation of [TZinfo](http://tzinfo.rubyforge.org/doc/). Bundles the TZInfo gem into Rails. Can represent a time in any time zone. Wraps the Ruby Time class with a zone.

~~~~ {.prettyprint}
>> Time.zone = 'Pacific Time (US & Canada)'
=> "Pacific Time (US & Canada)"
>> Time.now
=> Tue Jul 08 16:21:38 -0700 2008
>> Time.now.in_time_zone
=> Tue, 08 Jul 2008 16:22:01 PDT -07:00
~~~~

But [ActiveSupport::TimeWithZone](http://api.rubyonrails.org/classes/ActiveSupport/TimeWithZone.html) does not throw exceptions for invalid or ambiguous times. Instead, it uses arbitary simplifying interpretations. Those interpretations are different from those of Time.

~~~~ {.prettyprint}
>> Time.zone = 'US/Pacific'
=> "US/Pacific"
>> spring_invalid = Time.zone.local(2008, 3, 9, 2, 15)
=> Sun, 09 Mar 2008 03:15:00 PDT -07:00
>> fall_ambiguous = Time.zone.local(2008, 11, 2, 1, 15)
=> Sun, 02 Nov 2008 01:15:00 PDT -07:00
~~~~

Some general discussions: http://ryandaigle.com/articles/2008/1/25/what-s-new-in-edge-rails-easier-timezones

> "Set the Time.zone variable to the local timezone. All further date manipulations will automatically reflect this local time while being saved to the database in UTC."

Thorough discussion, including upgrade info at: [Rails 2.1 Time Zone Support: An Overview](http://mad.ly/2008/04/09/rails-21-time-zone-support-an-overview/)

INITIAL REVIEW NEEDED
