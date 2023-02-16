These pages explain how the Student Council pages work.

# Landing page

The landing page URL is [.org/representation/student-council](https://oxford-dev.ukmsl.net/representation/student-council/).

This page should only be updated a few times a year - for example, when the membership of the Steering Committee changes. 

The page contents are implemented as follows:

| Section | Method | Updated |
| --- | --- | --- |
| What is student council? | Simple text | Very rarely |
| Link to page for next Council meeting | Pink Button | Immediately after each Council meeting |
| Upcoming Student Council meetings | White Button widget showing events* | Automatically, once event is created |
| Steering Committee | [Green Button](https://github.com/Oxford-SU/oxfordsu.org/wiki/Green-Button) | Whenever membership changes |
| Link archive of Council minutes | Pink Button | When a new academic year begins |



***


# Council meeting page template

To simplify the creation of pages for each Council meeting, a generic template has been created here. 

## The numbers, what do they mean?

There are typically twelve meetings of Student Council each academic year. These are referred to by a six-character code that notes the _year_, _term_ and _week_ of the meeting.

* Year: Last two digits of the calendar year
* Term: MT for Michaelmas term, HT for Hilary and TT for Trinity
* Week: the number of the week that meeting takes place in, followed by w.

For example, 23ht7w means "the Student Council that took place in Week 7 of Hilary Term, 2023".


# Archive 

The archive uses [Green Button](https://github.com/Oxford-SU/oxfordsu.org/wiki/Green-Button), nested within Accordions for each academic year. 


![image](https://user-images.githubusercontent.com/63597895/219341300-21a9d58e-7904-4c56-8442-53de215d9b11.png)

<details><summary> 💡 Pro tip: how to make it much easier to edit Green Buttons within Accordions</summary> 

Accordions don't operate properly when you are editing the page, meaning their content is only editable in the 'source' - by directly editing the HTML. Not everyone is comfortable with this. 

But there is a way to edit the contents of accordions. This is done by **temporarily** deactivating the CSS and JavaScript that powers the Accordions. This is done by:

* Going to the CSS tab
* Selecting **all** of the CSS
* Pressing Ctrl + / to 'comment out' all of the code (it should turn light grey)
* Doing the same to the JavaScript
* Saving the page - it will be temporarily non-functional to all users
* Making the changes in the WYSIWYG editor
* Reversing the above by using Ctrl + / on all CSS and Javascript again
* Save and publish, and check on an incognito tab

</details>


***


### Storing Council papers for the long term

Note that while Council documents are uploaded to the website so members can access them, this is not a long-term storage solution for such files.

The SU operates a Sharepoint folder where important documents are stored in a future-proof, reliable manner. Documents should not be stored only on the website, as then they are vulnerable to being accidentally lost, deleted or overwritten as the website evolves.

**Any important file, such as Council or Board minutes, must be stored in this sharepoint as well as on the website.**
