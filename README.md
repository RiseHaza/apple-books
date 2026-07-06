[Apple Books](https://apify.com/jupri/apple-books?fpr=data)

# Welcome To Apple Books Scraper

![dont be sad readme is here](https://images.apifyusercontent.com/dnwgA8DF0Cb90q8FRY3JN3pV9GcfxX5z_IaY8PUb1YI/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL0p1cHJpR0gvcmVzb3VyY2VzL21haW4vY2F0cy9jYXRmcmFtZS5wbmc.webp)

## 🍊 About Apple Books

![enter image description here](https://images.apifyusercontent.com/X0p3RxeEWtRFVUkcA2tM6O0v7v5IomOikACxfM8duGY/w:1800/cb:1/aHR0cHM6Ly91cGxvYWQud2lraW1lZGlhLm9yZy93aWtpcGVkaWEvY29tbW9ucy8xLzE5L0Jvb2tzXyUyOGlPUyUyOS5wbmc.webp)

**Apple Books** (known as **iBooks** prior to iOS 12) is an [e-book](https://en.wikipedia.org/wiki/E-book) reading and store application by [Apple Inc.](https://en.wikipedia.org/wiki/Apple_Inc.) for its [iOS](https://en.wikipedia.org/wiki/IOS), [iPadOS](https://en.wikipedia.org/wiki/IPadOS) and [macOS](https://en.wikipedia.org/wiki/MacOS) operating systems and [devices](https://en.wikipedia.org/wiki/List_of_iOS_devices). It was announced, under the name iBooks, in conjunction with the [iPad](https://en.wikipedia.org/wiki/IPad) on January 27, 2010,[[2]](https://en.wikipedia.org/wiki/Apple_Books#cite_note-SpecialEvent-2) and was released for the [iPhone](https://en.wikipedia.org/wiki/IPhone) and [iPod Touch](https://en.wikipedia.org/wiki/IPod_Touch) in mid-2010, as part of the [iOS](https://en.wikipedia.org/wiki/IOS) 4 update.[[3]](https://en.wikipedia.org/wiki/Apple_Books#cite_note-4.0-3) Initially, iBooks was not pre-loaded onto iOS devices, but users could install it free of charge from the [iTunes](https://en.wikipedia.org/wiki/ITunes) [App Store](https://en.wikipedia.org/wiki/App_Store_(iOS)). With the release of [iOS 8](https://en.wikipedia.org/wiki/IOS_8), it became an integrated app. On June 10, 2013, at the [Apple Worldwide Developers Conference](https://en.wikipedia.org/wiki/Apple_Worldwide_Developers_Conference), [Craig Federighi](https://en.wikipedia.org/wiki/Craig_Federighi) announced that iBooks would also be provided with [OS X Mavericks](https://en.wikipedia.org/wiki/OS_X_Mavericks) in Fall 2013.[[4]](https://en.wikipedia.org/wiki/Apple_Books#cite_note-4)[[5]](https://en.wikipedia.org/wiki/Apple_Books#cite_note-5)

## 🍊 About This Actor

**Features :**

- ⭐ Search Books
- ⭐ Scrape Book Info
- ⭐ Scrape Book Reviews
- ⭐ Scrape Author Data

## 🍊 Tutorial

### 🍿 Parameters

| Input | Type | Description |
| --- | --- | --- |
| `query` | ***string array*** | Query, Search Terms or URL |
| `limit` | ***integer*** | Number of results (per-query) |

### 🍿 Basic Usage

Search anything (Books, Audio-books, Book series)

```
{ "query": ["sponge bobs"], "limit": 10 }
```

Autodetect URL for possible contents

```
{ "query": ["https://books.apple.com/us/book/pride-and-prejudice/id395534643"] }
```

### 🍿 Advanced Usage

***APPLE Query Language (AQL)***

```
[ <COMMAND:> | # | @ ] [ <NAME> | <ID> | <KEYWORD> | <URL> ] [ /<SECTION> ]
```

***Possible QUERY  values***

| Format | Example | Description |
| --- | --- | --- |
| **<*KEYWORDS*>** | `square pants` | ***Search Anything*** |
| `book:<KEYWORDS>` | `book:python` | Search books |
| `audio:<KEYWORDS>` | `audio:love story` | Search audio books |
| `series:<KEYWORDS>` | `series:harry potter` | Search book series |
| **book:<*BOOK_ID*>** | `book:1037193578` | ***Book Data*** |
| `/info` | `book:1037193578/info` | Book info (default) |
| `/reviews` | `book:1037193578/reviews` | Book reviews |
| `/related` | `book:1037193578/related` | Related books |
| `/series` | `book:1037193578/series` | Related book series |
| `/author-books` | `book:1037193578/author-books` | Author other books |
| **audio:<*AUDIOBOOK_ID*>** | `audio:1442174040` | ***Audio-Book Data*** |
| `/info` | `audio:1442174040/info` | Audio-Book info (default) |
| `/reviews` | `audio:1442174040/reviews` | Audio-Book reviews |
| `/related` | `audio:1442174040/related` | Related Audio-Books |
| `/series` | `audio:1442174040/series` | Related Audio-Book series |
| **series:<*SERIES_ID*>** |  | ***Book Series Data*** |
| `/info` |  | Series info |
| `/book` |  | Series books |
| **audioseries:<*SERIES_ID*>** |  | ***Audio-Book Series Data*** |
| `/info` |  | Series info |
| `/book` |  | Series books |
| **author:<*AUTHOR_ID*>** | `author:79595314` | ***Author Data*** |
| `/info` | `author:79595314/info` | Author info (default) |
| `/books` | `author:79595314/books` | Author books |
| `/audios` | `author:79595314/audios` | Author audio-books |
| **https:<*URL*>** | `https://books.apple.com/...` | ***Start URL*** |

## 🍊 Input Examples

![](https://images.apifyusercontent.com/vU5VRUMH0ybjlE3zERFXtaYbrwwd_VfDJRBuwoAgr7U/w:1800/cb:1/aHR0cHM6Ly93d3cuaGVhbHRocHJvY2hpcm8uY29tL3dwLWNvbnRlbnQvdXBsb2Fkcy8yMDIyLzA5L3VuZGVyLWNvbnN0LmpwZw.webp)

## 🍊 Output Sample

![](https://images.apifyusercontent.com/vU5VRUMH0ybjlE3zERFXtaYbrwwd_VfDJRBuwoAgr7U/w:1800/cb:1/aHR0cHM6Ly93d3cuaGVhbHRocHJvY2hpcm8uY29tL3dwLWNvbnRlbnQvdXBsb2Fkcy8yMDIyLzA5L3VuZGVyLWNvbnN0LmpwZw.webp)

## 🍊 Support

⚡️ Feel free to [reach out](https://console.apify.com/actors/6hcGPKSl53CWotdcd/issues) to the developer for any issues or suggestions for improvement.

![](https://images.apifyusercontent.com/o_-neKI6WLhgkP-7mZJvwUt9r0nRB4R6iF3cyty6t8Q/w:1800/cb:1/aHR0cHM6Ly9hcGlmeS11cGxvYWRzLXByb2QuczMudXMtZWFzdC0xLmFtYXpvbmF3cy5jb20vNVN4Wmh3WXdwa25GazhlazktY2F0LmdpZg.webp)