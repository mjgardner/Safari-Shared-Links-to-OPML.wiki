[Electric River](http://rss2.io/electric/) is Dave Winer’s latest river-of-news RSS reader running on the desktop. Here’s how to use [my stylesheet](https://github.com/mjgardner/Safari-Shared-Links-to-OPML/blob/master/WebFeedSources2OPML.xslt) to import your [Safari “Shared Links” feeds](https://support.apple.com/kb/PH21468) into it: 

1. Type into Terminal:

        curl -O https://mjg.ph/safari2opml && \
        xsltproc -o ~/Library/Application\ Support/electronRiver/river5/lists/safari.opml \
                 WebFeedSources2OPML.xslt ~/Library/Safari/WebFeedSources.plist

1. There is no step 2.