# Design Dilemmas

## What the app needs to do:
* Retrieve the article files from the filesystem
* Create an index; render the main page (list of articles)
* Extract the metadata out of the articles
  * Use this metadata to build the main page: show summaries, author names, avatars, etc
  * Use this metadata to add tag cloud, search functionality
  * Search should probably also find words within articles... but is it worth rolling my own when there are far better solutions that exist already?
* Render each article
  * Don't display the metadata
  * Convert markdown to HTML
  * Apply styles

## What frameworks/modules am I using?

### Express
I want to use it, and hopefully it's ok to do so. I feel that in this case it provides the right level of simplicity/functionality -- I don't think I'll need something with any more features (e.g. Bootstrap) but at the same time using something lower level like Connect (or Node's `createServer`) might not be efficient in terms of demonstrating my ability to develop a web application.

If I am going to use Express, then this task really becomes a matter of finding (or writing where appropriate) the various middleware modules.

### [Marked](https://github.com/chjj/marked)

What I'll be using to parse/render the markdown content. I'll need it because it looks like Jade's filters won't work if I'm loading the markdown content programmatically from the provided files.

## Workflows

### Creating the index page
- Look in the directory to find all the article files
- Grab and parse the metadata blocks from the files
- Loop over all the articles, feed the metadata into the index template to render them as a set of 'article objects' with titles, author names, previews, et cetera.

### Creating the article views
- Grab the file for a given article
- Parse the metadata to create the 'head content' for the article (Author name, date, pic, et cetera)
- Remove the metadata block
- Parse the article body to html and render

## To DB or not to DB
I've been debating internally as to whether I should be importing the markdown files into something like MongoDB or not, mainly because it seems like everyone else uses it whenever they can. 

### Pros
* File system access can be temperamental sometimes?
* Would help to pre-process the documents, as a way of avoiding doing work on a per-request basis?
* It's trendy lol

### Cons
* Are database calls are slower than filesystem access?
  * Sometimes they are, sometimes they aren't? I don't have the experience to make this call really.
* Another layer to deal with (especially since I've only used it once before)
* Is it necessary? The articles are given to me as files in a directory, and hosted on git; the directory contents can be cloned from the repo, etc.
* Processing time should be negligible? (I have no experience to inform me as to how this assumption scales)
* A directory watching approach would allow better integration with other apps/workflows - as well as cloning from git, they can be edited in place with any editor, new files can be added, etc. 
  * If articles are edited or added, the database would need to be refreshed -- an unnecessary extra step

Ultimately it looks like maintaining a database would be duplicating work. I just hope that processing the markdown documents on the fly isn't too inefficient. There's probably another way entirely that I don't know about...

I *could* generate html versions of the articles and save them back to the filesystem where they could be served up directly as static pages... but that doesn't really feel like a modern approach? I'm still a little concerned about doing work at page load, however -- it feels like I should be trying to do as much work as possible at the point of less frequent tasks, e.g. only when new articles are added. BUT if the retrieval and processing of files from the filesystem isn't done at the time of the user's request, then it would have to be scheduled behind the scenes (e.g. periodically checking for changes, and regenerating the model so that new/altered articles become available and the index of articles reflects all additions/deletions.)

