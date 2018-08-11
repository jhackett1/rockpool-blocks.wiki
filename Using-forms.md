Using a plugin, a Gravity form can send data to Salesforce as a new lead or case.

**[Schema diagram for that here.](https://drive.google.com/file/d/1pXf8opNPo-YbR4su1JPPTsKY3qS2Jd_X/view?usp=sharing)**

Configure this by creating a new gravity form or editing an existing one, then go to the **Settings -> Salesforce: Web-to-Lead** tabs. You can map the data collected in the form to those that exist in your Salesforce instance.

There are three ways to use Gravity forms on the website.

## In a pop-up modal

The website supports a pop-up intended to hold a form for new investors to register. This form is a Gravity form. 

You can choose which Gravity form appears in the pop-up modal by going to **Customise -> Modal Forms -> Gravity Form ID** and pasting in the ID for the Gravity form you want to show.

Other options in this area affect the Login button in the website header and the benefits displayed alongside the form in the pop-up, on larger screens.

## Embedded in a landing page template
This is best for forms that you want to show prominently at the top of a page as part of a call to action.

First create your form by going to **Forms -> New form** in the Wordpress dashboard. Once saved, record the ID number of the form in the list.

1. Create or start editing your landing page
2. In the right hand pane, under the **Document** tab and the **Page Attributes** collapsible pane, select the **Landing Page (with form)** template.
3. Under the **Rockpool sections** pane, paste the form ID from earlier into the **Gravity form ID** box.

In these settings, you can also provide a subtitle and choose whether to display dynamically generated **contact** and **call to action** sections.

## With a shortcode
This is better for forms that appear in the body of a page, and aren't necessarily part of a call to action at the top of the page.

In the main body of the post or page editor screen, choose the **Shortcode** box and paste in the shortcode of the Gravity form you want to display.

Gravity form shortcodes look like `[gravityform id=2]`, where 2 is the ID of the form you've created.

