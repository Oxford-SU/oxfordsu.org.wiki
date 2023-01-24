This is a step-by-step guide to creating a Student Council meeting on the old site.

It will later be forked or overwritten to focus on the new site.

## Key ingredients

* Complete set of papers
    * Agenda
    * Minutes of last meeting
    * Officer reports
    * Motions
    * Other reports
    * Appendices

* Meeting details
    * Deadlines for notifications, submitting amendments, etc
    * Teams meeting link and/or meeting location
    * Accurate list of attendees
    * Details of who 'owns' motions etc

* Council meeting page template

## Step by step

1. **Create a child page** of the [Student Council page](https://www.oxfordsu.org/representation/student-council/) page
    1. Note that this page is not currently used as the landing page for Council; instead another, very similar, page is used. This discrepancy has been sorted in the new site, so don't worry about it for now.

1. **Name the page** using the year/term/week code - so for the third meeting of the Hilary term of 2023, it's 23ht3w.

1. **Copy/paste in the HTML and CSS** from a previous Council meeting's page

    1. You can find these at [oldcouncilpage.html](https://raw.githubusercontent.com/Oxford-SU/oxfordsu.org/main/archive/oldcouncilpage.html) and [oldcouncilpage.css](https://raw.githubusercontent.com/Oxford-SU/oxfordsu.org/main/archive/oldcouncilpage.css), for simplicity.

1. Upload all of the reports and documents to the page, via the link button on the page editor. This has to be done one at a time. 

1. Update the content to match the agenda, papers, links and timelines of the new Council meeting.

    1. This is _incredibly fiddly_ on the website's own editing area, directly in the HTML.
    1. It will be _much_ less fiddly on the new website, but not completely smooth.
    1. [Here's one I made earlier](https://github.com/Oxford-SU/oxfordsu.org/blob/main/archive/23ht3w.html).


1. **If there will be online votes cast by Council members**, a referenda will need to be created. 

    1. This is done in MSL's back end, [accessible here](https://www.oxfordsu.org/admin/referenda/). 
    1. Assuming the electorate is the same as last week's Council, the referenda settings are:
        1. Title: Votes 23ht3w
        1. Organisation: Student Council
        1. Motion group organisation: _I think I know what this will be but will need some confirmation._
        1. The rest can be derived from [looking at the past meeting's settings](https://www.oxfordsu.org/admin/referenda/motiongroups/422).

1. Test the page - check all the links, etc.

    1. You've been saving regularly this whole time, right? Right?