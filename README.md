# RedNote Exporter

A free browser extension that saves images and videos from RedNote (Xiaohongshu, 小红书) posts and exports note lists to CSV. It works on xiaohongshu.com and rednote.com, needs no account, and processes everything in your own browser.

**[Add to Chrome](https://chromewebstore.google.com/detail/rednote-exporter/peadpgjojnooldamfigkfbdiahhffjlm)** · [Website](https://rednote.lab115.com/) · [简体中文](https://rednote.lab115.com/zh/) · [繁體中文](https://rednote.lab115.com/zh-tw/) · [한국어](https://rednote.lab115.com/ko/) · [日本語](https://rednote.lab115.com/ja/) · [Tiếng Việt](https://rednote.lab115.com/vi/)

![RedNote Exporter](https://rednote.lab115.com/img/og-en.jpg)

## What it does

- **Download a whole post.** Tick the images, video and text you want and save them in one click. Live Photos keep their motion clip.
- **One folder per post.** Files go into a folder named after the post title and are numbered in order: `title_1.jpg`, `title_2.jpg`, and so on.
- **Capture as you scroll.** On the home feed, search results, a profile or your Collections, every note you scroll past is collected and de-duplicated.
- **Export to CSV.** Title, author, publish time, like, collect, comment and share counts, and links. Opens in Excel, Numbers or Google Sheets.

| Download a post | Export a note list |
| --- | --- |
| ![The Download Post tab listing a post's video and images](https://rednote.lab115.com/img/en-01-post-download.webp) | ![The Export Note List tab with captured notes](https://rednote.lab115.com/img/en-03-note-list.webp) |

## How to use it

1. Install the extension from the [Chrome Web Store](https://chromewebstore.google.com/detail/rednote-exporter/peadpgjojnooldamfigkfbdiahhffjlm).
2. Open xiaohongshu.com or rednote.com: a post, the home feed, search results, a profile or your Collections.
3. Click the extension's icon in the toolbar. The side panel opens.
4. Choose **Download Post** and click **Download**, or choose **Export Note List**, scroll the page to collect notes, and click **Export CSV**.

## Guides

- [How to download a RedNote (Xiaohongshu) video to your computer](https://rednote.lab115.com/guide/save-video/)
- [How to save all images from a RedNote (Xiaohongshu) post](https://rednote.lab115.com/guide/save-images/)
- [How to export RedNote (Xiaohongshu) notes to Excel (CSV)](https://rednote.lab115.com/guide/export-csv/)
- [rednote.com vs xiaohongshu.com: saving posts from either site](https://rednote.lab115.com/guide/rednote-vs-xiaohongshu/)

中文教程：[视频保存到电脑](https://rednote.lab115.com/zh/guide/save-video/) · [一次保存整篇笔记的图片](https://rednote.lab115.com/zh/guide/save-images/) · [笔记导出 Excel](https://rednote.lab115.com/zh/guide/export-csv/)

## Good to know

- **Video quality.** The extension saves the original upload whenever the page offers it, which rednote.com currently does. On xiaohongshu.com the page usually offers only the stream its web player uses, which can be lower resolution, for example 720p.
- **One post at a time.** There is no "download a whole profile" yet.
- **Empty CSV columns.** Only search results return the full collect, comment and share counts. The home feed and profile pages return the like count only. A blank cell means RedNote didn't provide the number.
- **Languages.** English, 简体中文, 繁體中文, 한국어, 日本語 and Tiếng Việt.

## Privacy

Notes, images and videos never pass through our servers. The extension reads only what the RedNote page you are browsing has already loaded, and it has no account. It sends anonymous usage counts to our own statistics server. The full list is in the [privacy policy](https://rednote.lab115.com/privacy/).

## Feedback

Found a bug or missing a feature? [Open an issue](../../issues) or write to help@lab115.com.

This extension is not affiliated with or endorsed by Xiaohongshu (RED / RedNote). It handles publicly visible content only and is meant for personal and research use.
