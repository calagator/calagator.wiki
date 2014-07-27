Notes re AeA Oregon Council Calendar

# Introduction

This page describes the AeA Oregon Council calendar web pages, and gives ideas for getting the events into Calagator.

The AeA (formerly American Electronics Association) Oregon Council has a calendar of events. It would be very nice to get events from that calendar into Calagator. The calendar is HTML, not in hCal or iCal, and the prospects for getting it into a standard calendar markup are very low. (The calendar is part of a national calendaring system, so there appears to be no local control. And for the AeA (and for some other organizations) the calendar is a path into a proprietary registration system.)

The AeA calendar, however, is well-structured. So it should be possible to parse it -- and associated pages for individual events -- so that the events can be added to Calagator.

# Details

## AeA Calendar Location

The calendar is here: http://www.aeanet.org/events/EventsCatalog.cfm?tab=Reg&Council=REOR

(There is a less useful form of the calendar here: http://www.aeanet.org/AeACouncils/ORCouncilStart.asp\#Events It is less useful because: (1) it is less complete, and (2) some of the links to individual event pages ask for passwords.)

## AeA Calendar Page Structure

You can think of the calendar page as an index of events. It lists the events with a link to an event page for each event. The individual event pages include the details; it's the individual pages that we need to scrape.

On the calendar page, an index to an event looks (with some white space removed) like:

~~~~ {.prettyprint}
<TR>
<TD class="Listing2" width="100"><B>Jul 26, 2008<BR>West Linn, OR</B></TD>
<TD class="Listing2"><SPAN class="EventTitle"><A href="EventsCatalog.cfm?Product_Major=OR070801"><B>Party in the Pinot</B></A></SPAN> <IMG src='/Common/Images/RedKey.gif'><BR><p><font face="Arial" size="2">Celebrate Oregon’s High-Tech Industry with over
400 of the area’s top technology executives and service providers at AeA’s
Annual Gala, Party in the Pinot!</font></p></TD>
</TR>
~~~~

It looks like each pointer to an individual event page is a relative address of the form:

> `EventsCatalog.cfm?Product_Major=`, followed by a couple of letters, followed by a number

The address is relative to \`http://www.aeanet.org/events/\` So we can find all the event index entries, and in particular, all the pointers to individual event pages like this:

> Loop on: **Find the next `EventsCatalog.cfm?Product_Major=`, followed by a couple of letters, followed by a numberWIKI PARSE WARNING: unterminated '\*'!** **If there is no next `EventsCatalog.cfm?Product_Major=`, then we're done with the event index entries. WIKI PARSE WARNING: unterminated '\*'!** **If there is an event index, parse the individual event page -- which is '`http://www.aeanet.org/events/`' + `EventsCatalog.cfm?Product_Major=`, followed by a couple of letters, followed by a number -- for event detailsWIKI PARSE WARNING: unterminated '\*'!**

## AeA Individual Event Page Structure

This page includes (among other things) a series of tables within tables. Most of the detailed even information is in an inner table.

### url

This is simply the URL of the individual event page

### summary

We can use the text within the TITLE tags, for instance:

~~~~ {.prettyprint}
<TITLE>AeA Event: 07/26/2008 - Party in the Pinot - West Linn, OR</TITLE>
~~~~

### dtstart

One place to find the start date is in a cell within one of the innner tables. It appears that we can get the start date -- but not the time -- by searching for "Date: " and converting the remainder of the cell to a date. The cell will look like this:

~~~~ {.prettyprint}
<td align=left><font style="font-family:arial;font-size:12px;font-weight:bolder;">Date: Jul 26, 2008</font></td>
~~~~

The string that comes after "Date: " must be converted to a date, and should be combined with the time, which is described below

### description

The next row has a single cell that contains a description of the event, like this:

~~~~ {.prettyprint}
<tr><td align=left colspan=2><font style="font-family:arial;font-size:12px;"><p><font face="Arial" size="2">Celebrate Oregon’s High-Tech Industry with over 400 of the area’s top technology executives and service providers at AeA’s Annual Gala, Party in the Pinot!</font></p></td></tr>
~~~~

When grabbing this description, replace end-of-line characters with spaces, and then compact adjacent spaces.

### Time

Getting the start and end times is harder because the label "Time" is in a different row and cell from the actual times. We will see something like this (some white space removed):

~~~~ {.prettyprint}
<tr bgcolor="e0e0e0">
  <td align="left" valign="middle">&nbsp;</td>
  <td align="left" valign="middle"><font style="font-family:arial;font-size:12px;font-weight:bolder;">Activity</font></td>
  <td align="center" valign="middle"><font style="font-family:arial;font-size:12px;font-weight:bolder;">Time</font></td>    
</tr>
    
<tr bgcolor="f0f0f0">
  <td align="center" valign="middle">
    <input type="CHECKBOX" value="1" name="e_OR070801_SINGE_000000" id="e_OR070801_SINGE_000000" style="border-width=0;"></td>
  <td align="left" valign="middle">
   <font style="font-family:arial;font-size:12px;">Single Ticket</font>
  </td> 
  <td align="center" valign="middle" nowrap>
    <span><font style="font-family:arial;font-size:12px;">06:00 PM - 11:00 PM</span>
  </td> 
~~~~

Thus, actual times are in a cell that is underneath "Time". (An event may have several sets of times associated with it. It is simplest to grab the first one.) So we can find the time with this REGEXP `/dd:dd [AP]M - dd:dd [AP]M/`. The start and end times must be combined with the date information we found earlier to derive `dtstart` and `dtend`

### location

Location, like time is separated from its label. Its form is not as simple as time. It is in an inner table, and may be split among cells. Here's a sample (white space removed):

~~~~ {.prettyprint}
<table width=100% border=0 valign=top cellspacing=0 cellpadding=0>           
  <tr><td align="left"><font style="font-family:arial;font-size:12px;font-weight:bolder;">Program Location</font></td></tr>
                    
  <tr><td align="left"><font style="font-family:arial;font-size:12px;">Oswego Hills Winery</font></td></tr>
                    
  <tr><td align="left"><font style="font-family:arial;font-size:12px;">West Linn, OR  </font></td></tr>
</table>
~~~~

So we can find the location by searching for `/Program Location/`, and then searching -- **within the same HTML table** -- for text within cells. That text should be combined, with the text from different cells separated by a comma and space. Extra whitespace should be stripped.

**To be described in more detail**

# Samples from AeA Calendar

## Sample AeA Calendar Source Page

Omitted because of length. Look here: http://www.aeanet.org/events/EventsCatalog.cfm?tab=Reg&Council=REOR

## Sample Individual Event Page

Omitted because of length. Look here: http://www.aeanet.org/events/EventsCatalog.cfm?Product\_Major=OR070801

INITIAL REVIEW NEEDED
