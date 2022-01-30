For those qho want to customize further with their own CSS in userChrome.css and `!important` rules, here is a growing documentation of main ids and tricks, sorted by category (ids and howtos for now).

See also [#112](https://github.com/aaFn/Bookmark-search-plus-2/issues/112) and https://github.com/Aris-t2/CustomCSSforFx/issues/109#issuecomment-402849175 for more.

# Ids

# Howtos
## Override minimum and maximum size of Firedox sidebar; to give more (or less) room to BSP2
Thanks to @Gitoffthelawn in https://github.com/aaFn/Bookmark-search-plus-2/issues/170#issuecomment-1022911448

    #sidebar-box {
        min-width: 0 !important;
    }
    
    #sidebar {
        max-width: 100% !important;
    }

