# When to use an accordion

Accordions are used when a page contains so much information that it risks being too long or visually complex for comfortable use. 

Accordions enable the user to navigate content easily by seeing only the 'top level' sections of information, and then being able to 'open' the accordion with the information they want. Only one accordion can be open at a time; when a new one is selected, the previous one closes automatically.

Examples of accordions on oxfordsu.org:

| Page | Screenshot |
| --- | --- |
| Council minutes archive | ![image](https://user-images.githubusercontent.com/63597895/225321036-ebb77f36-5f30-4098-894b-daad47514970.png) |
| Living sustainably | ![image](https://user-images.githubusercontent.com/63597895/219342353-d2453073-bf7d-494e-8b21-e1d85a01260b.png) |

# How to use accordions

You will need to add three bits of code to the specific page you are editing: one bit of CSS, a little bit of HTML, and one bit of JavaScript - in that order.

Don't worry, all you need to do is copy and paste.

# Step one: the CSS

First of all, copy this CSS snippet. It uses the SU's brand colours and styles.

```css


.accordions {
    margin: 20px auto;
}

.accordion-item {
    background-color: #fff;
    margin-bottom: 20px;
    border: 1px solid #ddd;
    border-radius: 5px;
}

.accordion-item .accordion-title {
    cursor: pointer;
    padding: 20px;
    transition: all 0.4s;
    border-radius: 5px 5px 0 0;
}

.accordion-item .accordion-title.active-title {
    background-color: #00c7b2;
    color: #f3f3f4;
}

.accordion-item .accordion-title h2 {
    margin: 0;
    font-size: 18px;
    display: flex;
    justify-content: space-between;
}

.accordion-item .accordion-title i.fa-chevron-down {
    transform: rotate(0);
    transition: 0.4s;
}

.accordion-item .accordion-title i.fa-chevron-down.chevron-top {
    transform: rotate(-180deg);
}

.accordion-item .accordion-content {
    display: none;
    line-height: 1.7;
    padding: 20px;
    background-color: #f9f9f9;
    border-radius: 0 0 5px 5px;
}

.accordion-item .accordion-content.active {
    display: block;
}

.accordion-item .accordion-content p {
    margin: 0;
    font-size: 1.2rem;
}
    
}
```

and paste it into the CSS tab of the page you're updating:

![image](https://user-images.githubusercontent.com/63597895/225322331-5af02295-cc5e-4730-921e-ec9483108c30.png)

[The definitive CSS code for accordions can be found here.](https://github.com/Oxford-SU/oxfordsu.org/blob/main/accordion/accordion.css)

# Step two: the content you want on the page

Copy the following HTML code:

```html
<div class="accordions">

  <div class="accordion-item">

    <div class="accordion-title" data-tab="item1">

      <h2>Accordion 1 <i class="fa fa-chevron-down" aria-hidden="true"></i></h2>

    </div>

    <div class="accordion-content" id="item1">

      <p>

        Accordion 1: Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat. Ut wisi enim ad minim veniam, quis nostrud exerci tation ullamcorper suscipit lobortis nisl ut aliquip ex ea commodo consequat.

      </p>

    </div>

  </div>

 

  <div class="accordion-item">

    <div class="accordion-title" data-tab="item2">

      <h2>Accordion 2 <i class="fa fa-chevron-down" aria-hidden="true"></i></h2>

    </div>

    <div class="accordion-content" id="item2">

      <p>

        Accordion 2: Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat. Ut wisi enim ad minim veniam, quis nostrud exerci tation ullamcorper suscipit lobortis nisl ut aliquip ex ea commodo consequat.

      </p>

    </div>

  </div>

 

  <div class="accordion-item">

    <div class="accordion-title" data-tab="item3">

      <h2>Accordion 3 <i class="fa fa-chevron-down" aria-hidden="true"></i></h2>

    </div>

    <div class="accordion-content" id="item3">

      <p>

        Accordion 3: Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat. Ut wisi enim ad minim veniam, quis nostrud exerci tation ullamcorper suscipit lobortis nisl ut aliquip ex ea commodo consequat.

      </p>

    </div>

 

<!-- Add a new accordion item here -->

 

  </div>

</div>
```
and paste it into the Content tab of the page you're editing.

This has to be pasted into the 'Source' version of the page, as shown here:

![image](https://user-images.githubusercontent.com/63597895/225325734-3c89154a-5b32-4d0e-bbc5-f169076a43dd.png)

If you save the page and look at the Content tab again, you should now see the accordion, with placeholder text. Feel free to update it.

# Step three: The JavaScript

Copy the following:

```js
$(document).ready(function(){
    $(".accordion-title").click(function(e){
        var accordionitem = $(this).attr("data-tab");
        $("#"+accordionitem).slideToggle().parent().siblings().find(".accordion-content").slideUp();

        $(this).toggleClass("active-title");
        $("#"+accordionitem).parent().siblings().find(".accordion-title").removeClass("active-title");

        if ( $(this).hasClass("active-title")) {
            $(this).attr( 'aria-expanded', 'true');
        } else {
            $(this).attr( 'aria-expanded', 'false');
        }

        $("i.fa-chevron-down",this).toggleClass("chevron-top");
        $("#"+accordionitem).parent().siblings().find(".accordion-title i.fa-chevron-down").removeClass("chevron-top");
    });
});
```

and paste it into the JavaScript tab of the page editor:

![image](https://user-images.githubusercontent.com/63597895/225323284-4b82b5fa-a938-4710-967a-a0dcbe02ed1c.png)

Don't forget to save!

## What if I need more than three accordions?

If you look at the HTML snippet, you'll see a line that says `<!-- Add a new accordion item here -->`. 

If you replace that with the below snippet, you will get a fourth accordion. This can be repeated as many times as you want.

You will need to make two simple tweaks. There's a little bit of the code that says `data-tab="item4">` - this appears twice per accordion. All you need to do is increase that number by one. So 

* for the fifth accordion, make it `data-tab="item5">`, twice. 
* for the sixth accordion, make it `data-tab="item6">`, twice.
* and so forth.

```html
<div class="accordion-item">

    <div class="accordion-title" data-tab="item4">

      <h2>Accordion 4 <i class="fa fa-chevron-down" aria-hidden="true"></i></h2>

    </div>

    <div class="accordion-content" id="item4">

      <p>

        Accordion 4: Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat. Ut wisi enim ad minim veniam, quis nostrud exerci tation ullamcorper suscipit lobortis nisl ut aliquip ex ea commodo consequat.

      </p>

    </div>

  </div>
```

## A tip for updating existing accordions

Editing the content of existing accordions can be made a lot easier by temporarily deactivating the JavaScript. 

You can do this in two ways - by either deleting the entire JavaScript code snippet (as long as you put it back!), or by temporarily 'commenting it out'. You do that by selecting the code, and pressing Ctrl-/. This 'greys out' the JavaScript. Pressing the same keys will reverse the process.

If you delete or 'comment out' the JavaScript, then save & publish the page, you will get a much easier-to-edit experience when updating the page's content. The page will temporarily look broken to users, but this is acceptable if it only lasts a few minutes.

**Just don't forget to restore the JavaScript and save the page!**



