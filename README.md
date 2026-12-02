# imloader

A small Python command-line tool that collects all images from a web page and downloads them into a local folder.

## Overview

Give imloader the URL of a web page and a folder name, and it fetches the page, extracts every `<img>` source, resolves relative URLs, and downloads the images — sending the page URL as the `Referer` header so sites that require one still serve the files.

## Features

- Interactive CLI prompts for the page URL and output folder name
- Parses the page with BeautifulSoup and collects all `<img>` tags
- Resolves relative image URLs against the page URL (`urljoin`)
- Downloads each image into `images/<folder-name>/`, keeping the original file name
- Prints per-image progress and a completion message

## Tech stack

- Python 3
- [requests](https://pypi.org/project/requests/) — HTTP fetching
- [BeautifulSoup4](https://pypi.org/project/beautifulsoup4/) — HTML parsing

## Installation

```bash
git clone https://github.com/Ahmedmsaber/imloader.git
cd imloader
pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

You will be prompted for two inputs:

```
Enter the URL of the webpage containing images: https://example.com/
Enter the name of the folder to save images in (e.g., your-name-folder): example-folder
```

Example output:

```
Image downloaded: 1.jpg
Image downloaded: 2.jpg
Image downloaded: 3.jpg
Image scraping completed.
```

Downloaded images are saved under the `images/` directory, inside the folder name you provided.

## Project structure

```
├── main.py                  # CLI entry point (prompts for URL and folder)
├── src/
│   └── image_grabber.py     # Page fetching, <img> extraction, image download
├── requirements.txt
└── LICENSE                  # MIT
```

## License

Released under the MIT License — see [LICENSE](LICENSE).
