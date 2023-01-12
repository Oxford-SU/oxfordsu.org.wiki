The Officer pages follow a set template, for consistency and to simplify the presentation of officer pledges and updates using MSL's widgets.

As of January 2023 each page has two widgets, {newslist} and {newslistpledges}. These are both `newslist` type widgets.

![image](https://user-images.githubusercontent.com/63597895/212078340-3deeda02-a2cf-471d-82d9-e5d99c85c5d9.png)


## Officer blogs
{newslist} delivers officer blogs (articles, etc - these are all the same, under the hood).

This widget displays articles from the Organisation of the associated officer - for example, the VP Academic Affairs organisation for the VPAA.

![image](https://user-images.githubusercontent.com/63597895/212077970-18805d87-841f-459e-b85a-f517a49706bc.png)



## Officer pledges
{newslistpledges} delivers officer pledges (formerly known as projects, also referred to as goals, etc).

This widget displays articles from the SU Work Organisation. It further filters those articles by tag, showing only the SU Work articles that are tagged with the role of that officer - for example, with the `vpaa` tag for the VPAA.
![image](https://user-images.githubusercontent.com/63597895/212078026-814b9ade-326d-48a9-a93f-8a9209a88746.png)


## Newslist design
Both widgets use the same `newslist` wrapper div CSS class. 

![image](https://user-images.githubusercontent.com/63597895/212078408-05b8d5ba-fb80-4d67-a787-b4e21bc495bf.png)

As of January 2023, the `newslist` CSS is defined in the [officer-pages.css](https://github.com/Oxford-SU/oxfordsu.org/blob/main/officer_page.css) file. This means a tweak to that CSS specification will affect all `newslist` widgets that are set to use the 'newslist' CSS class.

### Known issues
* The notch on the lower right of the square is missing. [Issue in issue log](https://github.com/Oxford-SU/oxfordsu.org/issues/13)

### Development ideas

* Discontinue the SU Work organisation, and instead use <Officer> Organisation articles tagged 'pledge' to power `newslistpledges`.