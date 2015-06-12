Welcome to the omni-scrape wiki!

* Implementation
 Note: omni_scrape uses Nokogiri and open-uri in order to handle page access and help with scraping.
 As such, you will need to require both of these along with omni_scrape at the top of your script file.  

 In your script file you will not only need to require the three gems, you will need to have installed both nokogiri and omni_scrape.  

Then you will need to write the following at the top of your script file (include OmniScrape) - no parentheses 
You can then use OmniScrape! :)

1.1 index

   -(1.2) CrawlScrape

   -(1.2.1) Calling the method

   -(1.2.2) How it works
   
   -(1.3) Localize

   -(1.3.1) Calling the method

   -(1.3.2) How it works



1.2 CrawlScrape

   1.2.1 Calling the method

         In order to call the CrawlScrape method, you will need to write:
         OmniScrape.CrawlScrape(url, depth, sub_url)

         the parameters are of type string, index, and string.
         after including Omniscrape (see *Implementation)

         e.g. OmniScrape.CrawlScrape
         ("http://en.wikipedia.org/wiki/List_of_massively_multiplayer_online_role-playing_games", 0, "http://en.wikipedia.org")

   1.2.2 How it works

         The CrawlScrape method takes three values: a url, depth, and a sub_url

         url : this is the page that you want to crawl from. The method will crawl all viable links from the 
               page.  

         depth: currently unimplemented just set it to 0.

         sub_url : Prefixes links that are internal to the site.



1.3 Localize

   1.3.1 Calling the method

         In order to call the Localize method, you will need to write:
         OmniScrape.Localize(url, depth, sub_url)

         the parameters are of type string, index, and string.
         after including Omniscrape (see *Implementation)

         e.g. OmniScrape.Localize
         ("http://www.w3schools.com", 1, "http://www.w3schools.com")

   1.3.2 How it works

         The Localize method takes three values: a url, depth, and a sub_url

         url : The page to begin crawling from.   

         depth: Determines how many layers deep to crawl.  Warning: Grows extremely fast!!! 

         NOTE: Currently duplicates pages linked to multiple times, this will be fixed soon.

         sub_url : Prefixes links that are internal to the site.




