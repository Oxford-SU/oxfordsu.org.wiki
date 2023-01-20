The [Training & Resources page](https://oxford-dev.ukmsl.net/get-involved/resources/) page is a searchable, filterable index of various training materials created by different parts of the SU.

It is an example of the central oxfordsu.org design pattern known as [White Button](https://github.com/Oxford-SU/oxfordsu.org/wiki/Design-patterns#green-button): the use of 'organisations' to enable searchable, visually-appealing lists of items (people, clubs, advice articles, campaigns, etc).

***

# Managing the Training & Resource page
1. [How the page works](#How-the-page-works)
2. [The widget](#The-widget)
3. [Topic subsubtitle](#Topic-subtitle-2)
4. [Topic subsubsubsubtitle](#Topic-subtitle-3)


# How the page works

The Training & Resources landing page is a `normal page` that uses the `Sidebar` template.

It does have page-specific CSS and JavaScript; these power the filter bar and the search bar.

There is some normally-implemented text at the top, as well as a button.

The majority of the page's content comes from a `groupinglist` widget.


# The widget

The widget is a standard groupinglist widget. 

Its full specifications are:
| Setting  | Choice |
| ------------- | ------------- |
| Organisation  | Resource Hub  |
| Include entire subtree?  | Yes  |
| Type filter  | Resource  |
| Attribute filter  | <blank>  |
| Show listing description?  | No  |
| Show organisation name  | No |
| Max number of items  | <blank> |
| Sort order  | Alphabetical  |
| Group by attribute set  | <blank> |
| Show attribute values for these sets  | Category|
| Override grouping template page | No  |
| Override grouping template page  | <blank> |
| Show search box  | No  |
| Search button caption  | <blank> |
| Use org web address for links  | No  |
| Disable links  | No  |
| Link target  | <blank>  |
| Show logo image  | Yes  |
| Logo image width  | 400  |
| Logo image height  | 400  |
| Logo resizing  | ResizeHeight  |
| Logo fill colour  | <blank> |
| Wrapper div ID  | `filterlist`  |
| Wrapper div CSS class  | `grouplist squares-groups`  |


This index is implemented as follows:

Each 'item' of training is a **child page** of the Training & Resource page. (These pages can have child pages of their own, if needed).

ADDITIONALLY, each 'item' of training has an MSL group created for it

The landing page uses a `groupinglist` widget. This widget displays a set of MSL groups of a specific category - in this case, `resource `- and shows them in alphabetical order.


# Topic Subtitle 1
# Topic Subtitle 2
# Topic Subtitle 3


### How the widget works

Widget content



***


### How to add a new resource

_Once you've drafted the content..._

1. Create the page

    1. Create a new child page of the Training & Resource page

    ![image](https://user-images.githubusercontent.com/63597895/213486332-3afcbc7b-a965-4119-aef4-eefb0faf9c50.png)

    1. Add a page name and page title (try not to use the word 'training' in the title)

    ![image](https://user-images.githubusercontent.com/63597895/213486585-e612209f-42cd-471b-8e16-fa1400cb62ca.png)

    1. 


1. test


