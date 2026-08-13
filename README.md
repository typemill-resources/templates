## Template Plugin

With the template plugin, you can store your own content templates or fetch predefined templates from your template server. The plugin requires a business license.

![Animated gif demonstrating the use of templates](media/live/typemill-template.gif){.center loading="lazy" width="820" height="489"}

Just activate the plugin, and you will see a new tab called "templates" on each page. You can store the current page as a template, creating collections of useful templates for pages. There is also a collection of templates that you can load from our template server.

## Available Templates

The following templates are available right now. We will enhance the list of available templates step by step.

* **Docs**: The template server provides a set of templates that you can use to write technical documentation. The templates are created by the [Good Docs Project](https://www.thegooddocsproject.dev) and are open source.
* **SOP**: Standard Operating Procedures ([SOPs](https://typemill.net/knowledge-hub/sop-standard-operating-procedure)) are are widely used in organizations of all sizes for maintaining standards and ensuring compliance. The template server provides templates for checklist SOPs, step-by-step SOPs, and flowchart SOPs in english and german language.

You can also individualize the templates and create your own template collection.

## Create Your Own Template Collection

To speed up your content process, it is often useful to create basic page structures using templates. This way, you can set up new pages with a click and customize the content quickly.

The best way is to create a new page, set up a general content structure, and then store it as a template. You can also load an existing template, modify it as you like, and then store it as your own template. If you want to update a template, load it first, change the content on the page, and then save it as a new template with a different name. Don't forget to delete the old template so your template collection stays clean and up-to-date.

## More Templates

We will constantly add more templates for different scenarios to the template server. The templates will be immediately available in your plugin without requiring an update.

## Changelog

### 1.1.0

- Fixed PHP 8.2–8.5 compatibility by declaring the previously dynamic `$message` property.
- Added the missing `use Typemill\Static\Translations;` import so translation calls resolve correctly.
- Removed deprecated `curl_close()` calls to avoid deprecation warnings in PHP 8.5.
- Fixed an array-to-string conversion warning in the remote-template error response.
