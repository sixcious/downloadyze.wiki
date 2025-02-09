Welcome to the Downloadyze Help Guide!

(This Help Guide is still in-progress; apologies for the inconvenience.)

### Getting Started
1. Set your [Browser Download Settings](https://github.com/sixcious/downloadyze/wiki/Browser-Download-Settings) (Disable the "Ask where to save each file" prompt)
2. Configure [Downloadyze's Download Settings](https://github.com/sixcious/downloadyze/wiki/Downloadyze-Download-Settings)
2. Learn about [Multi Page Actions](https://github.com/sixcious/downloadyze/wiki/Actions)
3. Learn about [Paths](https://github.com/sixcious/downloadyze/wiki/Paths)
4. Allow Access to [Private Windows](https://github.com/sixcious/downloadyze/wiki/Private-Windows) or [Local Files](https://github.com/sixcious/downloadyze/wiki/Local-Files) **(Optional)**

### Known Issues 

##### Downloading Complex Videos
Downloadyze can't download complex videos or streams and can't download videos from YouTube, so please use a dedicated video downloader instead. Sorry for the inconvenience.

Examples of videos Downloadyze can't download:
- `blob` URLs
- Videos that play in a `canvas` element

##### Managing Downloads
Downloadyze doesn't yet have a fully featured UI that allows you to view and manage your current downloads, but this feature is being developed and will be included in a future update. For now, you can use your browser's default download management screen by clicking the Manage Downloads button in the bottom-right part of the UI Window Setup screen or you can try using another downloader. You can also always stop and cancel any current downloads in Downloadyze by clicking the Stop button in the UI Window. Thank you for your patience and sorry for the inconvenience.

### Crawling Multiple Pages
Downloadyze is set up to cover most practical use-cases to download multiple pages, but it is not a URL Crawler. If you need to download multiple pages that are not linked together in a meaningful way (via a next link, incrementable sequence, or a button click), or if the pages are on different "levels" or directories, then you'll need to use a URL Crawler first (such as [Scrapy](https://scrapy.org/) or something similar) to grab the list of pages (URLs) that you want to download. You can then feed that list of URLs to Downloadyze using its "URL List" action.

### Report an Issue
Is there a question you can't find the answer to, or is something not working right? Or is there a feature that you'd like to see? Please, before leaving a low rating or review, feel free to [open an issue](https://github.com/sixcious/downloadyze/issues). I'll be notified about it immediately and reply to you with a fix as soon as I can!

### Other Ways to Get Help
You can also ask (or help answer!) questions by joining the Discord. If you need help with web development concepts — such as creating the right Selector or XPath for the Next Link — you can also try asking your question on Stack Overflow.

- [Discord](https://discord.gg/cZmZfg3prR)
- [Stack Overflow](https://stackoverflow.com/)

Thanks for using Downloadyze. ❤️ 