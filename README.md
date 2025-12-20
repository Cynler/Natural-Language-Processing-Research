# Natural Language Processing Technique to Quantify the Readability of Websites

Using the URL analysis on the Emacs wiki to show the relationship between Title Keywords in websites and Description Phrases for each links.

A readability score analyzes the sentence and vocabulary complexity of the language used in the website. For example, 7.0 means the website is written at a Grade 7 level, and 10.0 means the website is written at a professional level or above. 

To generate a readability score, words in a website are parsed with BeautifulSoup and recursively parse through all links on a website with given depth. 

It then randomly selects 20% of the words on the page.

Using the textstat library in Python, I compute Flesch-Kincaid readability scores of the pages.  

$206.835 - 1.015(\frac{total\ words}{total\ sentences}) - 84.6(\frac{total\ syllables}{total\ words})$

Then, using natural language processing techniques and string manipulation. I utilized the nltk library to identify meaningful phrases and words. Filtering out unnecessary characters like punctuation and tockenize what look like keywords in the site.

```bash
URL: https://orgmode.org/manual/Hyperlinks.html
Title: Hyperlinks (The Org Manual)
Title Phrases: Hyperlinks Org Manual, Org Manual, Hyperlinks Org
Title Keywords: Manual, Org, Hyperlinks
Description: Next: TODO Items, Previous: Tables, Up: The Org Manual [Contents][Index] 4 Hyperlinks Like HTML, Org provides support for links inside
Description Phrases: Index Hyperlinks Like, Previous Tables, TODO Items Previous, Tables Org, Items Previous, Hyperlinks Like HTML, Manual Contents, Like HTML Org, Manual Contents Index, Next TODO Items, links inside, Tables Org Manual, Org provides support, TODO Items, HTML Org provides, support links, Org Manual Contents, Org provides, Previous Tables Org, provides support links, Index Hyperlinks, Like HTML, HTML Org, support links inside, Items Previous Tables, Contents Index, Hyperlinks Like, Next TODO, Org Manual, provides support, Contents Index Hyperlinks
Description Keywords: support, inside, Next, Like, HTML, Tables, Manual, Index, Org, provides, links, Previous, Contents, Items, TODO, Hyperlinks
----------------------------------------------------------------------------------------------------
URL: https://orgmode.org/manual/Links-in-HTML-export.html
Title: Links in HTML export (The Org Manual)
Title Phrases: export Org, Links HTML export, Links HTML, HTML export, HTML export Org, export Org Manual, Org Manual
Title Keywords: export, HTML, Manual, Org, Links
Description: Next: Tables in HTML export, Previous: Headlines in HTML export, Up: HTML Export [Contents][Index]  Links in HTML export The
Description Phrases: Headlines HTML export, Previous Headlines HTML, export Previous Headlines, HTML export, Contents Index Links, Export Contents, Headlines HTML, Tables HTML export, HTML export HTML, Previous Headlines, HTML Export, Next Tables, Next Tables HTML, HTML export Previous, Links HTML export, Index Links, Contents Index, export HTML, export Previous, HTML Export Contents, Tables HTML, export HTML Export, Index Links HTML, Links HTML, Export Contents Index
Description Keywords: Next, Headlines, export, Links, HTML, Tables, Index, Previous, Contents, Export
----------------------------------------------------------------------------------------------------
URL: https://orgmode.org/manual/HTML-Export.html
Title: HTML Export (The Org Manual)
Title Phrases: Export Org Manual, Export Org, HTML Export, Org Manual, HTML Export Org
Title Keywords: Export, Org, HTML, Manual
Description: Next: LaTeX Export, Previous: Beamer Export, Up: Exporting [Contents][Index]  HTML Export Org mode contains an HTML exporter with extensive
Description Phrases: Previous Beamer, Org mode, Exporting Contents Index, Org mode contains, LaTeX Export Previous, HTML exporter extensive, Next LaTeX, Previous Beamer Export, Export Org, HTML Export, Export Exporting Contents, Export Exporting, Beamer Export, LaTeX Export, Index HTML, Exporting Contents, contains HTML, mode contains, Contents Index, exporter extensive, Index HTML Export, Contents Index HTML, Export Previous, contains HTML exporter, Next LaTeX Export, Beamer Export Exporting, Export Org mode, Export Previous Beamer, mode contains HTML, HTML exporter, HTML Export Org
Description Keywords: exporter, extensive, Next, mode, HTML, contains, Beamer, Index, Org, Previous, Contents, Export, Exporting, LaTeX
----------------------------------------------------------------------------------------------------
URL: https://orgmode.org/manual/Advanced-Export-Configuration.html
Title: Advanced Export Configuration (The Org Manual)
Title Phrases: Configuration Org Manual, Configuration Org, Export Configuration Org, Advanced Export Configuration, Export Configuration, Org Manual, Advanced Export
Title Keywords: Configuration, Manual, Advanced, Org, Export
Description: Next: Export in Foreign Buffers, Previous: Other Built-in Back-ends, Up: Exporting [Contents][Index]  Advanced Export Configuration Export hooks The export
Description Phrases: Exporting Contents Index, Built-in Back-ends, Back-ends Exporting Contents, Export Foreign Buffers, Export Configuration, Foreign Buffers Previous, Advanced Export, Next Export, Buffers Previous, Export hooks export, Index Advanced Export, Previous Built-in Back-ends, Previous Built-in, hooks export, Buffers Previous Built-in, Built-in Back-ends Exporting, Exporting Contents, Back-ends Exporting, Contents Index, Configuration Export, Advanced Export Configuration, Next Export Foreign, Export Foreign, Index Advanced, Foreign Buffers, Export hooks, Configuration Export hooks, Contents Index Advanced, Export Configuration Export
Description Keywords: Buffers, Next, hooks, export, Configuration, Built-in, Advanced, Index, Previous, Contents, Export, Foreign, Back-ends, Exporting
----------------------------------------------------------------------------------------------------
URL: https://orgmode.org/manual/Timestamps.html
Title: Timestamps (The Org Manual)
Title Phrases: Timestamps Org Manual, Org Manual, Timestamps Org
Title Keywords: Timestamps, Org, Manual
Description: Next: Creating Timestamps, Up: Dates and Times [Contents][Index]  Timestamps A timestamp is a specification of a date (possibly with
Description Phrases: Times Contents Index, specification date possibly, Timestamps timestamp specification, specification date, Times Contents, timestamp specification, Index Timestamps timestamp, Contents Index Timestamps, Timestamps Dates, Creating Timestamps Dates, Next Creating Timestamps, Timestamps timestamp, Dates Times, Contents Index, Next Creating, Timestamps Dates Times, Index Timestamps, date possibly, Creating Timestamps, timestamp specification date, Dates Times Contents
Description Keywords: Next, Timestamps, Dates, specification, timestamp, Creating, Index, Contents, date, possibly, Times
----------------------------------------------------------------------------------------------------
URL: https://orgmode.org/manual/Global-and-local-cycling.html
Title: Global and local cycling (The Org Manual)
Title Phrases: local cycling, cycling Org Manual, local cycling Org, Global local, Global local cycling, cycling Org, Org Manual
Title Keywords: local, cycling, Manual, Org, Global
Description: Next: Initial visibility, Up: Visibility Cycling [Contents][Index]  Global and local cycling Outlines make it possible to hide parts of
Description Phrases: local cycling, hide parts, cycling Outlines, make possible, Visibility Cycling, Index Global, Next Initial visibility, Cycling Contents, Index Global local, possible hide, Cycling Contents Index, Outlines make possible, possible hide parts, Initial visibility Visibility, Next Initial, local cycling Outlines, Contents Index, visibility Visibility Cycling, visibility Visibility, Outlines make, Visibility Cycling Contents, Global local, Global local cycling, make possible hide, Contents Index Global, Initial visibility, cycling Outlines make
Description Keywords: local, Next, cycling, parts, Outlines, possible, Cycling, visibility, Index, make, Initial, Visibility, Contents, hide, Global
----------------------------------------------------------------------------------------------------
URL: https://orgmode.org/manual/LaTeX-fragments.html
Title: LaTeX fragments (The Org Manual)
Title Phrases: fragments Org, LaTeX fragments Org, LaTeX fragments, Org Manual, fragments Org Manual
Title Keywords: fragments, Org, LaTeX, Manual
Description: Next: Previewing LaTeX fragments, Up: Embedded LaTeX [Contents][Index]  LaTeX fragments Org mode can contain LaTeX math fragments, and it
Description Phrases: fragments Org, Org mode, contain LaTeX, LaTeX Contents Index, Previewing LaTeX fragments, Index LaTeX fragments, fragments Embedded LaTeX, Contents Index LaTeX, Index LaTeX, Embedded LaTeX, Embedded LaTeX Contents, Next Previewing LaTeX, math fragments, mode contain LaTeX, mode contain, fragments Embedded, Previewing LaTeX, fragments Org mode, LaTeX math fragments, Contents Index, LaTeX fragments, LaTeX math, LaTeX fragments Embedded, LaTeX Contents, contain LaTeX math, LaTeX fragments Org, Next Previewing, Org mode contain
Description Keywords: Previewing, math, Next, mode, contain, Embedded, fragments, Index, Org, Contents, LaTeX
----------------------------------------------------------------------------------------------------
URL: https://orgmode.org/manual/Hooks.html
Title: Hooks (The Org Manual)
Title Phrases: Hooks Org Manual, Org Manual, Hooks Org
Title Keywords: Hooks, Org, Manual
Description: Next: Add-on Packages, Up: Hacking [Contents][Index] A Hooks Org has a large number of hook variables for adding functionality This
Description Phrases: Packages Hacking, Index Hooks Org, Packages Hacking Contents, large number hook, variables adding functionality, Next Add-on Packages, Add-on Packages, Hacking Contents Index, hook variables adding, Add-on Packages Hacking, large number, number hook, Contents Index, adding functionality, Hooks Org, Org large, Index Hooks, variables adding, Org large number, number hook variables, Next Add-on, Contents Index Hooks, Hacking Contents, Hooks Org large, hook variables
Description Keywords: large, functionality, Next, number, Packages, variables, Hacking, hook, Index, Hooks, Org, Contents, adding, Add-on
----------------------------------------------------------------------------------------------------
URL: https://orgmode.org/manual/ODT-specific-export-settings.html
Title: ODT specific export settings (The Org Manual)
Title Phrases: ODT specific export, export settings, export settings Org, specific export settings, ODT specific, settings Org Manual, Org Manual, settings Org, specific export
Title Keywords: specific, export, Manual, Org, ODT, settings
Description: Next: Extending ODT export, Previous: ODT export commands, Up: OpenDocument Text Export [Contents][Index]  ODT specific export settings The ODT
Description Phrases: ODT specific export, Index ODT specific, export commands OpenDocument, Extending ODT export, commands OpenDocument Text, ODT specific, specific export, export settings ODT, OpenDocument Text Export, Export Contents, commands OpenDocument, Text Export Contents, Index ODT, Contents Index ODT, specific export settings, OpenDocument Text, export commands, ODT export, Contents Index, Next Extending, Previous ODT export, export Previous, ODT export commands, export settings, Extending ODT, Text Export, Next Extending ODT, export Previous ODT, settings ODT, Export Contents Index, ODT export Previous, Previous ODT
Description Keywords: Next, specific, export, Text, OpenDocument, Index, commands, Previous, Contents, Export, Extending, ODT, settings
----------------------------------------------------------------------------------------------------
```

To further view the relevance of the language used in the website. I created a network graph using matplotlib to visualize the connections between title keywords and description keywords. It explores how the keywords are related to each other.

![keyword-relations-graph](./title-key-word-graph.png)

Once the emac website’s keywords and title relationship are explored, I want to explore how similar these keywords are to each other using similarity ratios. Which requires scipy and numpy library. This method measures the cosine of the angle between two non-zero vectors in a multi-dimensional space, which in our case will be vectors represent each keywords. To visually represent the relationship between how often my chosen keyword “backlinks” are represented and connected to each other and how readable they are for the average user.

![larange-polynomial-graph](./larange-polynomial-graph.png)



