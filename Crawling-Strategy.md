Welcome to the WebCrawling wiki!

-- Crawling workflow --

1. find web page

2. right click on target data

3. if iframe source exist in menu then move to iframe's url

4. view page source and find tag including target data

  if data exist : use bs4 (ex.04-06)

  if not   : confirm Ajax or not

    if Ajax : move to url and use bs4 (ex.07)

    if not  : use selenium (ex.08-10)

