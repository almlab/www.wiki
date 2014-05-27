For whoever is managing the website, you'll need to do a couple things before the new member content is up and running.

1. Unpack the delivered zip file in the `tmp` directory. Move the jpegs to `img/` and the xml to `xml/`.
2. Update `xml/members.xml` in two places. First, put the member's main panel content (in alphabetical order) in the section titled `Main panel content`. Then put their name in the sidebar area titled `Side panel content`.
3. Run `script/updateHTML.py`. This should generate all the html pages.
4. Check the website after a minute or so to see if it worked!