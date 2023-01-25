Green Button is a sitewide design pattern. Alongside White Button and Pink Button, it visually guides the user to take a particular action.

![image](https://user-images.githubusercontent.com/63597895/214583085-b8202fbc-940a-409b-9c10-b02a54917eeb.png)
_Green Button in use on an Advice article, to link to external resources and websites._

# When to use it

Green Button is for linking to simple resources - such as:

* Documents for downloading (meeting minutes, agendas, papers)
* A third-party website (for example, linking from our page on mitigating circumstances to the University's own page on mitigating circumstances)
* Listing members of a group that rarely changes (for example, Trustee Board members)

# What makes up a Green Button

* Image (optional)
* Main header
* Sub header
* Link

The background colour, hover behaviour, and row/column behaviour across different screen sizes are set at the site-wide level.

# How to use it

## Key points:

* You don't need to add any page-specific CSS. 
* Every _individual_ green button is created by one usage of `<div class="green_button">`.
* Every _group_ of green buttons is created by wrapping all of the individual ones in a `<div class="green_button_section">`.
* If you have multiple groups of Green Buttons on one page, they each need their own `<div class="green_button_section">` wrapper.
* The main header uses an `<h2>` tag
* The subheader uses an `<h6>` tag
* Any other `<h>` tag within a Green Button will not work properly.

## Step by step

### The basic Green Button

Whatever you want to be in a green button, wrap that in a `div` with the `green_button` class:

```css
<div class="green_button"> content here </div>
```

Make a new div for each green button - so if you have five documents for which you are creating links, you will use `<div class="green_button">` five times. 

Then, wrap ALL of the items in another `<div></div>`. Give that `div` the class `green_button_section`:

```css
/* This is the wrapper for multiple green buttons */

<div class="green_button_section">
    (All the individual items)
</div>
```

***

A worked version, without pictures

```css
/* This is the wrapper for multiple green buttons */

<div class="green_button_section">

    /* This is the wrapper for one individual green button */
    <div class="green_button">
        <h2>
            <a href="<Link URL here>">Example Text #1</a>
        </h2>
    </div>


    /* This is the wrapper for the next individual green button */
    <div class="green_button">
        <h2>
            <a href="<Link URL here>">Example Text #2</a>
        </h2>
    </div>

/* Need more than two green buttons? Here is where you can add in as many more as you like */

</div>
```
That will give you:

![image](https://user-images.githubusercontent.com/63597895/214576751-b1c02473-d21c-4728-932f-091d0ad0d423.png)


***

### Green Button with sub header

Just add in some text wrapped in a `<h6>` tag.

```css
<div class="green_button">
    <h2>
        <a href="https://www.ox.ac.uk/students/welfare/peersupport/finding-peer-supporter">Find a peer supporter</a>

/* Use these line breaks to make text line up properly across buttons that have text of different lengths. */
        <br />
        <br />
    </h2>

/* Here's the h6 text: */
    <h6>ox.ac.uk</h6>

</div>
```

That will give you:

![image](https://user-images.githubusercontent.com/63597895/214581813-0da0328e-715c-400b-ace7-d2a64830f642.png)


### Green Button with image

To add an image, place it (in an `img` tag) before the first bit of text.

```css
<div class="green_button">

    <img alt="" src="/pageassets/representation/sabbatical-officers/president/10.png" style="width: 100%; height: 100%;" />

        <h2>Michael-Akolade Ayodeji</h2>

        <h6>Sabbatical Trustee</h6>

</div>
```


That will give you:

![image](https://user-images.githubusercontent.com/63597895/214581660-66b0386d-5844-4d7d-8653-c1ce080fedbf.png)


***
# Examples of Green Button in action

![image](https://user-images.githubusercontent.com/63597895/214572763-75b23030-7ee5-4528-9f48-74e13abb509f.png)
![image](https://user-images.githubusercontent.com/63597895/214572875-6e82a29a-d6cd-4786-9a26-1b803dab25e6.png)

