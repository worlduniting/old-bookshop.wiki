This tutorial is meant to walk you through the basic setup of an environment for using bookshop on a Mac.

# Install Ruby
There are a few options for installing Ruby on your Mac. Most new Macs come with Ruby already installed, in which case, you can just use your current version (it should work fine) or go with a new installation.

Probably the best instructions for installing Ruby are [on the Ruby site.](http://www.ruby-lang.org/en/downloads/).

You can also consider using [RVM](http://beginrescueend.com/) (Ruby Version Manager), but this is a bit more advanced, for users who need to run different versions of Ruby.

# Gem Install bookshop
Rubygems or "Gems" is a package distribution platform for Ruby (one of the main reasons we chose to make bookshop a gem). This allows us to set all of the dependencies of bookshop so that when you install it, everything magically happens for you. It also is cross platform, which is even better.

Rubygems should already be installed (it comes bundled with your Ruby installation). If your version of Ruby or Rubygems is older, you may need to issue "gem update --system" to upgrade Rubygems, and then "gem update" to upgrade your local gems.

For the most part, you should be able to install bookshop from the command-line (terminal) by typing "gem install bookshop".

# Install PrinceXML
After the install finishes, you should see a message in your terminal that says:

> Install PrinceXML:
> http://www.princexml.com/download/

so let's go ahead and do that.

PrinceXML is the conversion tool that takes the HTML/CSS/JS and turns it into a PDF. Go to [their download site for platform specific instructions on installing.](http://www.princexml.com/download/)

* Of note: PrinceXML is not open source, but they do provide a free license. In other words, you can use the downloaded software for free. The only caveat is that the generated pdf's will have a small logo stamp on the first page. Considering the feature-set of their product, we felt it was a fine tradeoff. If you want to generate a pdf without the logo stamp, you can either buy their license (a bit pricey) or use DocRaptor, which only charges a small monthly fee.

# Choose Your Text Editor
At this time we have not integrated bookshop into any particular text-editor. bookshop is strictly command-line. You will need a text-editor to edit your book's code.

We tend to recommend [Textmate](http://macromates.com/). It is not free, but it is one of the most well-used, especially within the Ruby community, which means you get a lot of great functionality and syntax highlighting.

Another free option is to use [Aptana Studio](http://www.aptana.com/products/studio3/download) which already comes with Ruby functionality. Or use [Eclipse](http://www.eclipse.org/) with the [RadRails Plugin](http://www.aptana.com/products/radrails/download).

You can also use any basic web editor like Dreamweaver, Frontpage, Contribute, etc. Since your book is essentially just HTML/CSS/JS, they should all work. We recommend that you install your specific editor's Ruby package.

# A Common Workflow
Generally speaking, when working on a book in bookshop, we find that we have the following workflow (applications in use):

1. A Text Editor - where we can edit the book code and other configurations.
2. A Command-Line Terminal - where we can issue bookshop commands like "bookshop build pdf"
3. A Browser - where we can view the generate HTML or PDF