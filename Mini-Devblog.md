## 29/01 - Day 1
Got the project in my inbox this morning. Today was about walking and thinking, and looking at the countless existing blog engines to discover the general patterns and best practices. Serendipitously, I'd been working on a new blog of my own using Hugo, so I'd at least gotten a grip on what is expected of a "blog engine"; the features, workflows, and so on. I noticed that the markdown files provided by Auth0 begin with metadata, just like how it works with Hugo — so I'm going to have to process the files in a similar way. 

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

Having gotten around that little problem, I'm not getting YAML exceptions any more, which revealed the fact that I've done something dumb regarding scoping of the array where I want to store/work with the articles. Javascript doesn't quite behave the way I want it to and so I think I'm going to have to spend the afternoon going deep into the nuts and bolts of scope in Javascript so I fully understand what I'm doing wrong, and what I should do instead. Alternatively, I could do what I've always done with Javascript in the past, and just move declarations around at random until everything magically works, but I'm tired of being in the dark on this issue and it's time to bite the bullet.

## 04/02 - Unmangling the date fields

Since the async readFile calls meant the articles were being stored in memory in the wrong order, I knew I'd have to sort them for display. Because the files are presumably able to be processed by Jekyll as-is, I had hoped I'd get away with just sorting them as strings (which I incorrectly assumed would work for YYYY-MM-DD order), but that's not the case. Partly because I was wrong (the time components wouldn't sort properly), and secondly because the date attributes aren't consistent. Some are in quotes, some aren't; at least one article is in 12hr time while the rest are in 24hr; and some values have leading zeroes while others don't. I think I'm going to need to carefully create my own date processing function to catch all the edge cases and turn all the dates into consistent javascript Date types before I can correctly sort them – this will also allow me to ensure that they're all displayed consistently.

Update: Looks like moment.js should be able to fix this for me easily. Fingers crossed.

Another update: Moment.js is magic. It must be what is being used behind the scenes on the actual Auth0 blog server, because it handles all the inconsistent formats just fine.

## 05/02 – Really crazy bug with really simple cause...

Started getting an inexplicable exception when trying to render the array of article objects as summaries via jade. At first I thought it was my sorting code, but that didn't seem to have caused the issue, so I had to uncomment all my debug console.log() statements, and read over the output line by line. Eventually I realised that some weird junk was being fed in as 'content' amongst all the rest of the articles – it looked almost like an article had been corrupted, or as if some other file was being read. Due to the joys of async filesystem calls, I didn't figure it out right away – and it didn't help that the culprit was a hidden file: turned out the culprit was .DS_Store. Probably should have realised that was going to create problems sooner or later. After I wake up I need to see about modifying my readFiles function to ignore anything it finds that isn't an article, but a good start would be to ignore filenames beginning with a period.

## 06/02 – Basic functionality achieved

Today I got the app to the point that it actually does what it's supposed to do: list all the articles and serve them up. Now it's just a matter of bugfixing/polishing/optimising/adding features. The first feature I need to add is pagination, which as always I've managed to overthink and overcomplicate.

The thing is, because the files aren't guaranteed to be ordered properly in the directory (as far as I can tell) I've been having to load them all to sort them anyway. But loading all of them and then only showing a subset of them (based on which page I'm on) kind of feels like wasted work/time. The simplest approach, and the one I'm going to implement first, is just to do an Array.slice() right before sending the array to the jade template. It's not very elegant, but it should work. I don't think I can really do it any earlier than after I've already sorted the array so it won't be any faster than loading them all, although it MIGHT save some time on the Jade side.

## 08/02 - Tag Cloud

Spent the last couple of days dipping back into hard CS topics to figure out how I want to implement tag cloud functionality - in the end, after cooking up various approaches on my own and then agonising over the relative computational complexity involved, I've concluded that the best approach is to just use Lazy.js:
- It's slower than for loops, but it's faster than all the other methods - and it scales well
- It's like a million times easier to read
- Functional approach, always refreshing/fun compared to classic imperative patterns
- I will be able to implement the feature in like a couple of hours, instead of a couple of days.

I don't feel the time I spent working on my own algorithms from first principles was wasted - for one, now I genuinely understand why I've chosen to discard those approaches in favour of using Lazy, and secondly, the whole process has significantly improved my understanding of computational complexity and big O notation - so not only do I understand what I've decided to do, but I'm better able to convey that understanding on paper/whiteboard.