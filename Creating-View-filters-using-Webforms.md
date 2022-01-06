Creating View filters using Webforms
=======================================

**This guide covers how Webforms are used to control the markup of Views filters on the Defence website, and how to create a new filter form.**

Several pages on the Defence website use Views to expose content in insertable Blocks that feature exposed filters, e.g. [Base listing](https://www.defence.gov.au/about/base-locations "https://www.defence.gov.au/about/base-locations") and the [FOI Disclosure log](https://www.defence.gov.au/about/accessing-our-information/freedom-information/disclosure-log "https://www.defence.gov.au/about/accessing-our-information/freedom-information/disclosure-log").

These are inserted to pages using a custom Paragraph type called 'Def View Embed'.

They use a combination of View’s default filtering and sorting controls (Views Exposed Filters) and Webforms.

*   [How does it work?](#How-does-it-work?)
*   [Why not just use Views Exposed Filters?](#Why-not-just-use-Views-Exposed-Filters?)
*   [Steps](#Steps)
    *   [1\. Creating the View Block](#1.-Creating-the-View-Block)
    *   [2\. Creating the Webform](#2.-Creating-the-Webform)
    *   [3\. Adding the Webform to the View](#3.-Adding-the-Webform-to-the-View)
    *   [4\. Exposing the View Block](#4.-Exposing-the-View-Block)
    *   [5\. Adding the View to a page](#5.-Adding-the-View-to-a-page)
    *   [6\. Updating Config sync to allow importing the Webform](#6.-Updating-Config-sync-to-allow-importing-the-Webform)
    *   [Optional: Auto-scrolling to the results after filtering has been run](#Optional:-Auto-scrolling-to-the-results-after-filtering-has-been-run)

How does it work?
-----------------

Filtering is presented to the user by embedding a webform in the View header, that duplicates the View filter controls but offers far more control over their HTML markup:  

This Webform then submits to the URL of whatever page the View lives on. This method effectively reloads the View page pre-loaded with the desired filter criteria.

One side effect is that AJAX cannot be used for seamlessly reloading the View without also reloading the page.

Why not just use Views Exposed Filters?
---------------------------------------

Ideally, form control styles would be applied by simply adding a class to the View’s display itself via the UI, and having a subset of styles that only apply to the child elements of wrappers using that class.

However the DDSS design system CSS library `theme.min.css` applies styles at a per-element level, so single-class styling can’t be used without duplicating a large amount of source SASS files.

Views also does not offer a simple way to control the HTML of its filters (Views Exposed Filters) without many messy layers of twig templates. This combination of factors means Webforms is the most viable option for applying the DDSS classes to filter controls at a per-field level.

Steps
-----

### 1\. Creating the View Block

1.  Create a new View with the display set to ‘Block’. Give the display name a clear ID following this format:  
    `block_view_VIEW_CONTENT` e.g. `block_view_base_location`
    
2.  Expose whatever content you require. The display mode can be whatever you want (fields, table, display suite etc).
    
3.  Set up any filters you need, including filtering/searching/sorting. In each exposed filter’s settings, take note of the `filter identifier` value; this will be needed later for the webform.
    
4.  Copy the file `core/modules/views/templates/views-view.html.twig` to `themes/custom/defence8ui/templates/views/`. You may need to copy this from a fresh copy of Drupal 9, or you can copy an existing View template.
    
5.  Name it like so:  
    `views-view--VIEW-ID--DISPLAY-ID.html.twig`,  
    e.g. `views-view--base-listing--block-view-base-locations.html.twig`  
      
    The View ID can be found in the View’s editing URL. The display ID can be customised in the View’s ‘Other’ settings:  
    
6.  Comment out the line exposing the filter controls. This will prevent the View controls rendering to the page, but they will still be available to the View.  

### 2\. Creating the Webform

1.  Under `/admin/structure/webform`, create a new webform to act as the View filter controls. Name it 'Views exposed form - VIEW NAME' e.g. Views exposed form - FOI disclosure log. In the description, include a link to the page on which it will appear:
  
2.  Under the webform fields, create a corresponding field for each of the View’s exposed filters (non-exposed filters don’t matter, as their value can’t be changed by the user). Be sure their `key` matches the Views exposed filter they relate to. If it doesn’t, it’s easier to change the field ID in the View than in the webfom:  
   
Ensure the field’s properties align with the corresponding View controls, e.g require field, empty/all values, placeholder text etc.
    
3.  For each field, set the wrapper class to `custom: form-group`  
    
4.  Then, set the CSS class of the element itself to `custom: form-control`. This is what applies the DDSS styles to the form.
    
5.  For the Submit button, add the classes `btn btn-primary px-2`. `btn-primary` makes the button red, `btn-secondary` makes it grey:  
   
6.  If the form requires a Reset button, add it in as a ‘Basic HTML’ element, and apply the classes `btn btn-secondary px-2` to the anchor under ‘Source’ view. Set the path of the anchor to be whatever page the View will appear on (note this path may not work in all environments, depending where you’ve deployed the work):  
      
7.  Under the form’s ‘Settings > Form’ tab, ensure:
    
    1.  ‘Display reset button’ is unchecked (this duplicates the reset button, which will send the user to an unwanted page, unlike our custom reset button)
        
    2.  ‘Allow all elements to be populated using query string parameters’ is unchecked - we’re prepopulating the View filters, not the webform.
        
    3.  Set the form’s method to `GET (Custom)` and set the ‘Form Action’ to the URL of the page on which the View will appear - this is what allows the webform to prepopulate the View controls via URL parameters.
        

### 3\. Adding the Webform to the View

Once the webform is created:

1.  Edit your View Block
    
2.  Under ‘Header’, add the webform via `Header > Add > Rendered Entity - Webform`.
    
3.  Add in the webform ID from its URL to include the right form.  

### 4\. Exposing the View Block

For the View to be inserted into a page, the View block itself must first be added to a hidden template region:

Blocks listed here will be available to the Paragraph type `Def View Embed`.

**Note**: if a View contains an error or a missing element, Drupal will automatically disable it and prevent it appearing in the ‘Place block’ list. If your View Block doesn’t appear, ensure the View isn’t disabled under `admin/structure/views`.

### 5\. Adding the View to a page

To add the View to a page:

1.  Create/edit the desired page
    
2.  Open the dropdown list next to ‘Add Def Alert’ and select ‘Add Def View Embed’
    
3.  Under ‘View Block', search for the View name. If it doesn’t appear, ensure it’s been added to the Hidden region and the View is not disabled  
  
4.  Save the page and view it. Ensure the URL used in the Webform settings and reset button (if any) corresponds with that of the page
    
5.  Fill out the form and submit. If everything is set up correctly, it should reload the same page with the View filters applied. You should check each filter individually to ensure the desired behaviour.
    

### 6\. Updating Config sync to allow importing the Webform

As the View’s webform is specific to that View, it should be managed as config rather than treated as content.

**To avoid config import issues when promoting the work to higher environments, be sure to push up the config ignore change in a separate commit before pushing the rest**.

Otherwise, config import will fail complaining of the View depending on a webform that will no longer exist after import runs. By default, Drupal will import all config changes, _then_ apply any ignore/override rules the next time an import is run.

To start managing the webform as config, it must be added to the ‘Config ignore’ list as an override:

1.  In a code editor, open `/config/default/config_ignore.settings.yml`
    
2.  Under `ignored_config_entities`, add an override line for the new webform using the webform name, which can be found in the URL when editing the webform:  
    `- '~webform.webform.WEBFORM_NAME'`  
      
    
    This forces config management to import the config entity matching this name (wildcards on partial names don’t work e.g. `~webform.webform.views_exposed_form_*`).
    

### Optional: Auto-scrolling to the results after filtering has been run

As the View can be placed anywhere in a page and cannot load results via AJAX, filtering and sorting will snap the user to the top of the page.

If you want to jump immediately back to the form, you can add the new form to the existing Drupal behavior `snapToFormResultsList` inside `themes/custom/defence8ui/src/js/no-module/custom.js:`

```
// Snap the user to webform results, if using one to supplement View Exposed Filters

function snapToFormResults($formId, $indicator) {
    // Get the URL and query parameter, if any
    const url = window.location.search,
        urlQuery = url.split("?")[1];

    /* Check if:
     *
     *  - a search has been run
     *  - if the query parameter is about the base (in case there are other parameters injected
     *    by the page
     *  - an existing fragment exists, to stop duplicates caused by searching multiple times
     *
     * If the a valid search was run, append the form ID onto the URL to snap there
     */
    if (
        urlQuery !== undefined &&
        urlQuery.includes($indicator) &&
        !urlQuery.includes("#")
    ) {
        window.location.href += $formId;
    }
}


Drupal.behaviors.snapToFormResultsList = {
    attach: function(context, settings) {
        snapToFormResults("#webform-submission-views-exposed-form-bases-listing-node-1289-add-form", "base_name=");
        snapToFormResults("#webform-submission-views-exposed-form-foi-disclosur-node-1833-add-form", "combined_search=");
        ...
        snapToFormResults("#WEBFORM_ELEMENT_ID", "UNIQUE_QUERY_PARAMETER");
    }, // End attach
}; // End Drupal.behaviors.baseListingSnapToResults
```
