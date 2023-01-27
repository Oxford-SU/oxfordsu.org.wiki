Generally, we aim to have as few page templates in use as possible. That makes it easier to keep the website broadly consistent.

One of the few exceptions is the template called `Sidebar with advice info`. 

This is a `Sidebar` template with two modifications: magenta banners above and below the page content, with critical information for users who may be in distress.

It's important that this warning be exactly the same on every single Advice page, which is why the content is defined at the page template level rather than on each page itself.

Any page created as a child page of the Advice & Wellbeing landing page will inherit this template automatically. 

If you do not want the banners to appear, go to the Style tab when editing the page, and choose your preferred template.

# Examples

| Screenshot      | Description |
| ----------- | ----------- |
| ![image](https://user-images.githubusercontent.com/63597895/215114322-b1e3fe40-8167-4dfe-aa49-7d333cc9f79c.png)      | Top banner (as of 27 January 2023)|
| ![image](https://user-images.githubusercontent.com/63597895/215114384-63867f5e-231d-4e71-ac78-31b9bf9499d3.png)   | Bottom banner (as of 27 January 2023)        |

# Updating this template

The `Sidebar with advice info` template is within the `Oxford22` skin (as of January 2023, the only 'skin' on the website).

The following code snippets are inserted into the Public template area, when editing the `Sidebar with advice info` template:

### Banner above content:

```html
<section class="news secNav tornPaper magentaBg">
  <div class="container">
    <div class="col">
      <h3 style="margin-top: -30px">
        If someone's life is in danger, call 999 immediately.
      </h3>
      <h6 class="white">
        We make every effort to keep links to other websites up-to-date. If you
        spot a broken or incorrect link, please
        <a class="white" href="mailto:advice@oxfordsu.ox.ac.uk">let us know</a>.
      </h6>
      <br />
    </div>
  </div>
</section>

```

### Banner below content

```html
<section class="news secNav tornPaper magentaBg">
  <div class="container">
    <div class="col">
      <h1 style="margin-top: -30px">Contact advice</h1>
      <h3>
        <a class="white" href="mailto:advice@oxfordsu.ox.ac.uk"
          >advice@oxfordsu.ox.ac.uk</a
        >
      </h3>
      <h3 class="white">07436225637 / 07436225630</h3>
      <h6 class="white">10:30 - 12:30 during term time (not fridays)</h6>
      <h6 class="white">
        If someone's life is in danger, call 999 immediately.
      </h6>

      <br />
    </div>
  </div>
</section>


```

To update the banner(s), edit the above sections of HTML accordingly, within the `Sidebar with advice info` template.