## 29/01 - Day 1
Got the project in my inbox this morning. Today was about walking and thinking, and looking at the countless existing blog engines to discover the general patterns and best practices. Serendipitously, I'd been working on a new blog of my own using Hugo, so I'd at least gotten a grip on what is expected of a "blog engine"; the features, file formats, and so on. I noticed that the markdown files provided by Auth0 begin with metadata, just like how it works with Hugo — so I'm going to have to process the files in a similar way. 

I still have a little way to go in terms of learning/refreshing myself on the frameworks I'll need for this project. I'm hoping I'll be allowed to use express.js, as its one I've been wanting to try for a while, but haven't had a chance yet. Just waiting to hear back from the company, I don't want to look like I'm making things too easy. 

## 30/01 - Still planning/thinking/designing...
So far I've still mainly been working out how to approach the task. What I'm going to end up with is probably going to be a rudimentary Node.js imitation of Hugo -- working with simple markdown files for articles and serving them up according to a specified theme. I'm kind of using it as my target in terms of functionality and UX, but I'm studiously refraining from actually reading the source for ideas as to how they do specific things -- not that reading source in Go would substantially help me write in Node (especially since I don't know Go).

I haven't heard back yet re: using Express but I'm just going to go for it as I'm eager to get to coding. My first 'milestone' to aim for is getting the framework up and running, serving up the skeleton of what will become the index or article list. I might also take the time at this stage to see how I can apply the Auth0 CSS to the generated page -- if it looks like it might be too difficult then I'll set it aside, but if I can get it working I feel like it will add a lot of polish with fairly minimal effort on my part. I still have some learning to do though -- mainly Jade at this stage, as I'm still not 100% getting how it applies styles, and I need a bit more practice before I'd be fully comfortable passing text dynamically into the templates -- javascript strings work, but is there a better way?

## 01/02 - Working with Jade

I've spent the last couple of days trying to develop a comprehensive understanding of Jade, and unfortunately what I've come to understand is that it's not capable by itself of doing what I need it to do - namely rendering arbitrary markdown files as webpages on demand. Its inbuilt filters are compile-time only, meaning I can't pass markdown from the JS router (in turn from the markdown files in the directory) and have it translated to html. The solution (courtesy of [this stack question](http://stackoverflow.com/questions/7549627/passing-raw-markdown-text-to-jade?rq=1)) seems to be a javascript function which is itself capable of the conversion, passed with the render() call into Jade: 

Javascript:

    var md = require('marked');
    res.render('view', { md:md, markdownContent:data });

Then Jade:

    div!= md(markdownContent)

That's my biggest problem solved, so I could at least get my app to bare minimum functionality now. However, I still haven't succeeded in creating a template that really *looks* like a blog, and while that's a secondary/subsequent issue it's still bothering me a lot. I'd feel a lot more confident if I had an attractive template into which I can insert the text once I've got the processing/conversion pathway done, which is the opposite to the way I usually think. In the past I've always thought a lot more bottom-up, concerning myself with the "back end" before worrying about presentation, but as this is such a visual task I feel like my priorities have been reversed. I'm still enjoying the challenge, though!

## 02/02 - Steady progress

Had some solid breakthroughs last night and today – app is now parsing the article files, extracting metadata, and isolating the post body content. I'm using the node module [`front-matter`](https://www.npmjs.com/package/front-matter) to help with this – there are many YAML front matter parsers like it, but this one is mine. Well, not mine, but it had 60,000 downloads on NPM in the last month, which I would say is a fairly solid wisdom-of-crowds endorsement. The only problem I've encountered is that (at least) one of the blog files I've been provided has a duplicate key in the front matter, which causes a js-yaml exception. I'm going to work out what to do about that after dinner, in terms of handling such cases as gracefully as possible, although in a real implementation it feels like it would be reasonable to place the onus on the post author/user not to do something like that? That aside, I still need to work out how I'm going to present/style the content, both in terms of the list view and the individual article view. For the list view, I want something kind of like that 'centre-title-box' element, only with the content justified to the left (with some padding). I feel like everything I need is already in the templates somewhere, and I just need to have another sit down and experiment until I find the elements I want.

## 03/02 - Duplicate keys in YAML front matter

I've been reading/thinking about this problem and based on [this issue](https://github.com/nodeca/js-yaml/issues/166) on the repo for js-yaml, the ideal solution is probably to fix the post files – YAML containing duplicate keys is not considered valid YAML, and throwing the exception is apparently the desired behaviour. I *could* mess around with the `front-matter` module and invoke the option on the js-yaml parse call which relaxes this restriction, but 1. It'd be an ugly hack and require maintaining my own version of front-matter for this project, and 2. overwriting duplicate keys *might* lead to unpredictable/undesirable results. While it does feel a little presumptuous to cast blame on the post files rather than finding a way to accomodate them as-is, given the YAML spec says there *MUST* not (vs. *should* not) exist duplicate keys, I feel it's a reasonable call to make. If I can find a graceful way to do it, I might compromise and see if I can get my app to at least not crash completely when it encounters the bad keys. I'm not sure I can automate the removal of the bad keys from the file (as I might need to choose which of the two duplicates I actually want to keep on a case by case basis)

