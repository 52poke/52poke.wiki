> Inazuma is the new front-end server for 52Poké Wiki, naming after [Shock Drive](https://wiki.52poke.com/wiki/%E9%97%AA%E7%94%B5%E5%8D%A1%E5%B8%A6%EF%BC%88%E9%81%93%E5%85%B7%EF%BC%89).

## Background

52Poké Wiki is an instance of MediaWiki. The wiki has over 200,000 pages and thousands of templates. A fair amount of pages are quite complex and one page may takes seconds of CPU time to be parsed and rendered to HTML by the parser of MediaWiki.

The daily page view of 52Poké Wiki varies from 500k to 2m and as a non profit we definitely cannot afford these requests to be handled by MediaWiki.

Currently we use a Nginx cache layer which prevents 91% request going through MediaWiki, and the cache is purged with `cdn-url-purges` events sent by MediaWiki, and eventually [ngx_cache_purge](https://github.com/FRiCKLE/ngx_cache_purge) will delete the page cache file.

The request flow as follows:

![52Poke current drawio](https://user-images.githubusercontent.com/518069/201986510-56bbaa74-88d2-4988-8181-eb5f5007af2e.svg)

Current cache purging flow:

![52Poke timburr drawio](https://user-images.githubusercontent.com/518069/201986604-9980e686-6234-4960-9971-38a83a8d0fd9.svg)

In certain circumstance, MediaWiki can enqueue massive amount of `cdn-url-purges` events, such as a template used by thousands of articles is edited. The current implementation will purge large amount of cache in this case, causing the backend MediaWiki instance under heavy load and unable to handle requests.

## Architecture

Planned request flow:

![52Poke inazuma 1 drawio](https://user-images.githubusercontent.com/518069/201987411-d38c24a0-0642-4004-b96a-a5a4d2fe9862.svg)

Planned cache purging flow:

![52Poke inazuma 2 drawio](https://user-images.githubusercontent.com/518069/201987444-504d3f91-e607-4f8e-9a7d-26017234517a.svg)