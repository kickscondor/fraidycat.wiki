Since I'm experiencing some rejections from the Chrome Web Store (and also had to jump through hoops for the Firefox Store), I'm cataloging the history here, so that I can refer back to it and be aware of my long-term strategy.

# Firefox Advice

The main thing for the Firefox store has been removing `eval` and `new Function()` calls from the extension. Some of the libraries that Fraidycat depends on have these calls littered here and there.

This resulted in the `npm run webext:safe` command, which simply uses regular expressions to neutralize these bits of code.

# Chrome Store

My first rejection came about on March 7th, 2020.

> "Spam and Placement in the Store"
>
> * Item has a blank description field, or missing icons or screenshots, and appears to be suspicious.

This was true - I was missing some icons. I also tried to clean up descriptions and update the screenshots.

The second rejection arrived on March 12th, 2020.

> "Spam and Placement in the Store"
>
> * Do not use irrelevant, misleading, or excessive keywords in item descriptions, titles, or metadata.
> * Please ensure that your item has a description that clearly and directly relates to its functionality.

My summary at this time was: "Follow from afar." Which is vague.

And my description was: "Fraidycat is an extension for following YouTube and SoundCloud accounts, Reddit subs, blogs (using RSS feeds), Instagram and Twitter accounts, Tumblr, as well as public TiddlyWikis."

I then went to the chrome-extensions mailing list for help.

* Had [a discussion](https://groups.google.com/a/chromium.org/forum/#!topic/chromium-extensions/VAQdcH6aAfw) with PhistucK, a truly helpful person, who told me that my description "has a lot of brands, so that may be an issue. If you put a specific example or two and instead of mentioning the rest, categorize them ('social media, discussion websites and blogs')."
* PhistucK also pointed me to Simeon Vincent, which led me to [this advice](https://groups.google.com/a/chromium.org/d/msg/chromium-extensions/TYnlLcniSfM/EBzHBq44AQAJ), which seems to verify that mentioning too many site names causes problems.
* I also discovered [this post](https://groups.google.com/a/chromium.org/d/msg/chromium-extensions/TYnlLcniSfM/CntNnZYnAQAJ) that further confirmed this.

I have now resubmitted with a longer description, stripped of site names. I'm okay with this because I don't rely on Firefox Add-on search traffic.