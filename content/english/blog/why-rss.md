---
title: "My Blog Has an RSS Feed Now"
meta_title: "RSS: What It Is and Why I Use It"
date: 2026-12-12T00:00:00+01:00
author: "Navid Mousavi"
tags: ["RSS", "Internet", "Technology", "Open Web", "Freedom"]
draft: false
---

When I was a teenager in the late 2000s, [RSS](https://en.wikipedia.org/wiki/RSS) felt like a magical thing. I could find a blog I liked, add it to my reader, and forget to check the site for weeks. And If the author had written something in the meantime, there it was right in my reader. Now that I'm the one with a blog that can go weeks without a new post, I wanted to make it as easy for you to keep up with my blog as possible, so I added an RSS feed.

I really miss how simple it was to follow someone. Nowadays, on social media, I can open an app to catch up with people I've chosen to follow, but end up scrolling past things the app thinks I should care about. It is not a mystery that Meta (and many others) use people's activity on their platforms to rank posts and recommend content from accounts they don't follow [1]. Don't get me wrong! I am not completely against the personalized advertisement, but I usually find the current situation irritating.
What we do in these apps helps companies predict which ads we'll respond to [2]. Richard Stallman notes that targeted advertising relies on tracking people and can push them to spend more [3], and I also think surveillance is the right word for it. Unfortunately, with so much of everyday life being tied to the web, I personally do less to push back than I'd like, but I still resent the idea of a company keeping track of what I read and watch just to sell me to sellers who want to sell to me!

When a feed keeps showing me more of whatever I clicked on last week, there is no way that I find what is left out. Getting stuck in this filter bubbles can be very dangerous [4]. You might correctly say that I could make a bubble of my own with RSS as well by following only people I agree with. However, the freedom of being able to see who's on my list and add someone who might change my mind is still there and is very valuable I believe.

#### Well, What is RSS?

[RSS](https://en.wikipedia.org/wiki/RSS) is an acronym, usually standing for Really Simple Syndication. An RSS feed is an XML file with a list of recent posts, where each entry can have a title, a date, a link, and a summary. When I publish something here, Hugo updates the RSS feed file as part of building the site, and if you have a feed reader, it can check this file, every now and then and show you what's new on the website.

That idea had already been around for years by the time I came across it. Netscape published RSS 0.90 under the name RDF Site Summary (another acronym of RSS) for the first time in March 1999. I like that the same idea still works on a small site like mine and I can publish a feed here which someone can follow with a reader I've never heard of.

#### How to follow this blog

If you already have a reader, copy the address below and add it as a new subscription. If you open the link in your browser and see a page full of XML tags, you've found the right file.

<p>
  <a class="blog-rss-link" href="/blog/index.xml">
    <svg width="16" height="16" viewBox="0 0 16 16" aria-hidden="true">
      <use href="/icons/rss.svg#rss-icon"></use>
    </svg>
    <span>Subscribe to the RSS feed</span>
  </a>
</p>

If you're new to RSS, looking for an open source and local reader, and already use Firefox, [Brief](https://addons.mozilla.org/en-US/firefox/addon/brief/) is my recommendation. If you are not a Firefox user most probably, [Feedbro](https://addons.mozilla.org/en-US/firefox/addon/feedbroreader/) should work for you. Feedbro's source code is not open, but everything runs local. If you would rather run a reader on your own server, [FreshRSS](https://github.com/FreshRSS/FreshRSS) is an open source option.

You have an RSS reader now, but when I'll write the next post, is still anyone's guess ;-)

#### References

- [1] [Meta: How AI influences what you see on Facebook and Instagram](https://about.fb.com/news/2023/06/how-ai-ranks-content-on-facebook-and-instagram/)
- [2] [Pew Research Center: How social media algorithms shape what people see](https://www.pewresearch.org/internet/2022/03/17/mixed-views-about-social-media-companies-using-algorithms-to-find-false-information/)
- [3] Stallman, R. (10 April 2016). [Target ads](https://www.stallman.org/archives/2016-jan-apr.html#:~:text=For%20some%20people%2C%20belief%20that%20ads%20were%20targeted%20at%20them). *Political Notes*.
- [4] [How social media echo chambers emerge (and why all your friends think Trump will lose)](https://www.oii.ox.ac.uk/how-social-media-echo-chambers-emerge-and-why-all-your-friends-think-trump-will-lose/)
