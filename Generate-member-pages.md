For whoever is managing the website, you'll need to do a couple things before the new member content is up and running.

First, clone this repo on your own computer. Do all the updates there and make sure they work before pushing them to the server.

_Note_: The script that converts xml to html is designed to work with python3.

1. Move pictures to `img/` and the xml to `xml/`.
2. Update `xml/members.xml` in two places. First, put the member's main panel content (in alphabetical order) in the section titled `Main panel content`. Then put their name in the sidebar area titled `Side panel content`.
3. Run `make`. This should generate all the html pages by calling the script in `bin/`.
4. Check the website after a minute or so to see if it worked!
5. Push your commits to the github.
6. I set up a thingy at Codeship, so it should automatically build the new page. If that doesn't work, you can either log into Athena, pull the new code, and do `make` to build, or you can just hit `almlab.mit.edu/make.php`.