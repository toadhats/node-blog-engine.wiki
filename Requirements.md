## Explicit requirements
* The articles are written in markdown format. 
* The end result should be a deployed web app that has a homepage that lists the articles and a page for each of the articles. 
* Bonus points for:
  * paging of articles
  * tag clouds
  * search

## Inferred/derived requirements
* The articles begin with a metadata section, like the Hugo blog engine uses. 
  * Need to parse this information and do something with it (e.g. article info in the list view, tag cloud), but more importantly strip it out before serving the actual page
* Article preview and "read more" functionality on the main/index page
  * The post metadata will help with this - it includes a "description" field I can use
  * This wouldn't really be a traditional "read more" approach (Description fields are not always the start of the post body text, but can be a summary of what the post will be about. This might actually be preferable for the content of this particular blog.)

## Extra bonus points
* Make the generated pages conform to Auth0 CSS styles
* Display gravatar images
* Work out what to do with "design" fields in metadata

