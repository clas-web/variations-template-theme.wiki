When WordPress loaded the determined template file, such as `index.php` or `tag.php`, these files have already been provided and setup to start the template file loading process.

*Note:* Some the explanations below apply to how the provided variations are loading and using the information.  If  a custom variation is based off of the default variation, then that variation should follow the same rules.

### Diagram

![Loading Diagram](https://raw.githubusercontent.com/clas-web/variations-template-theme/master/documentation/loading-template-files.png)


### Setup

Within each standard WordPress template file, the following functions are used to store relevant page information.  The explanations provided below are how the default variation uses each piece of data, but a custom variation could use the information in another manner.

- `vtt_set_page_content_type` 
	- Set the content type, which determines the file within the `templates\content` to be loaded.  For example, if the content type is `listing`, then the `templates\content\listing.php` will be loaded when the main content of the page is needed.
- `vtt_set_page_title`
	- Set the page's title.  The title is the primary title of a page and will be displayed prominently in the page's content.
- `vtt_set_page_listing_name`
	- Set the page's listing name (optional).  The listing name is used by some pages to provide additional data about the content of the page, such as 'Category` for a category archive page or 'Full-Text Search' for the search page. 
- `vtt_set_page_description` 
	- Set the page's description (optional).  The description is used to provide a summary of the content of the page, such as a category description for category archive pages. 
- `vtt_render_page`
	- Usually the last line of the template file, as this starts the process of loading the page and associated template files.

### Page

The starting point for the main page layout for the custom variation is the `page.php` found in the root of the `templates` folder.  This, like all other template files, can be overridden by a plugin or child theme.  The `page.php` contains the outline of every frontend page for a WordPress site with the `<head>` and `<body>` setup.

Within the `<body>` the main template parts are loaded.  The default templates parts are the header, main, and footer.  To filter the template parts are loaded, the vtt-main-template-parts filter can be used.

- **FILTER:** [vtt-main-template-parts](http://github.com/clas-web/variations-template-theme/wiki/hooks#vtt-main-template-parts)

The page template parts are loaded using the `vtt_get_template_part` function.

- `vtt_get_template_part`
	- Determines the template part that needs to be based on the parameters:
		- **$name:** The name of the template part file, such as 'content' would be 'content.php'. 
		- **$folder:** The folder to search for the template part file.
		- **$key:** A special key appended to the end of the filename, such as a custom post type like 'event' would look for 'content-event.php'.  If a file with this key is not found, then the default file is used.
			- It is recommended for most cases to use the `vtt_get_queried_object_type` function.

### Content and Content Template Parts

When displaying the content, the page information set in the WordPress template files are accessible using the following functions.

- `vtt_get_page_content_type` 
	- Get the content type, which determines the file within the `templates\content` to be loaded. Will return an empty string if the listing name is not set.
- `vtt_get_page_title`
	- Get the page's title. Will return an empty string if the listing name is not set.
- `vtt_get_page_listing_name`
	- Get the page's listing name. Will return an empty string if the listing name is not set.
- `vtt_has_page_listing_name`
	- Returns true if the listing name has been set.
- `vtt_get_page_description` 
	- Get the page's description. Will return an empty string if the description is not set.
- `vtt_has_page_description` 
	- Returns true if the page description has been set.