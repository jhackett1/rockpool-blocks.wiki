There are two ways to use Gravity forms on the website:

## Embedded in a landing page template
This is best for forms that you want to show prominently at the top of a page as part of a call to action.

First create your form by going to Forms > New form in the Wordpress dashboard. Once saved, record the ID number of the form in the list.

1. Create or start editing your landing page
2. In the right hand pane, under the **Document** tab and the **Page Attributes** collapsible pane, select the **Landing Page (with form)** template.
3. Under the **Extended Settings** pane, paste the form ID from earlier into the **Gravity form ID** box.

In these settings, you can also provide a subtitle and choose whether to display dynamically generated contact and call to action sections.

### Integrating with Salesforce
Using a plugin, a Gravity form can send data to Salesforce as a new lead or case.

Configure this by creating a new gravity form or editing an existing one, then go to the **Settings > Salesforce: Web-to-Lead** tabs. You can map the data collected in the form to those that exist in your Salesforce instance.

### Without using Gravity forms:
You could instead specify some HTML form embed code in the **Salesforce Form HTML** box, rather than providing the ID of a Gravity form.

This is useful if you've already created a form in external service like Salesforce. A form created there can be simply pasted in without any changes.

No field mapping is necessary.

As with any new form, this should be verified by making a test submission.

If you provide some HTML embed code **and a Gravity form ID**, both will be displayed on the page.

## With a shortcode
This is better for forms that appear in the body of a page, and aren't necessarily part of a call to action at the top of the page.

In the main body of the post or page editor screen, choose the **Shortcode** box and paste in the shortcode of the Gravity form you want to display.

Gravity form shortcodes look like `[gravityform id=2]`, where 2 is the ID of the form you've created.