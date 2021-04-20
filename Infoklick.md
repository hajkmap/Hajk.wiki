## Användargränssnitt
Infoclick-rutor visas för:
- **objekt i kartan** som användaren klickar och som returnerar värden
- **sökresultat** när användaren klickar in sig i ett resultat och visar detaljvyn

## Administration

### Värden från databasen
För att fånga upp värden från databaskolumner och visa i infoclickrutan ska man **hänvisa till kolumnens namn inom _curly brackets_**. Exempelvis hämtas värdet för kolumnen `postnr` på följande sätt:
```
Postnummer: {postnr}
```

och resulterar i följande ut till användaren:
> Postnummer: 123 45

Det är möjligt att **endast visa en viss text om ett visst värde finns**. Till det använder man if-syntaxen, enligt nedan:
```
Den här texten visas alltid. 
{{if {anll_id1}}}Den här texten visas bara om anll_id1 har ett värde.{{/if}}
{{if {anll_id1}="foobar"}}Den här texten visas bara om anll_id1s värde är "foobar".{{/if}}
```

### Formatering
Formateringen av text som visas för användaren görs med hjälp av Markdown (rekommenderat tillvägagångssätt) eller HTML.

#### Markdown
Hajk stödjer hela Markdown enligt specifikationen för [GitHub Flavoured Markdown](https://github.github.com/gfm/).

Exempel på bra ställen att börja med Markdown är [här](https://www.markdowntutorial.com/) och [här](https://remarkjs.github.io/react-markdown/). 

Dessutom finns stöd för **tabeller**, de skapas så här:
```
| Kolumn 1  | Kolumn 2 |
| --------  | -------- |
| Foo       | Bar      |
| Bar       | Foo      |
```

För ett längre exempel som kan användas rakt av i Hajk, se Appendix A.

### HTML
Det är även möjligt - dock ej rekommenderat - att tillåta användning av HTML i infoclick. Inställningen hittas i administrationsgränsittet, under Verktyg->Infoclick. Det finns få anledningar att tillåta HTML då all formatering som kan uppnås med den kan lättare uppnås med Markdown.

### Läsa in värden från andra plugins
Vissa plugins, exempelvis `DocumentHandler` kan tillhandahålla inforutan med komponenter som skapas inne i pluginet. Varje plugin har ett eget syntax för vad den förväntar sig för att skapa komponenten, se respektive plugins dokumentation. Det som är gemensamt är att den så kallade @@-syntaxen används, exempelvis:
```
** Länkar från dokumenthanteraren **
{atag@@documenthandler}
```

# Appendinx A. Ett längre Markdown-exempel
Följande Markdown stöds fullt ut i FeatureInfo.
```
# H1
## H2
### H3
#### H4
##### H5
###### H6

Alternatively, for H1 and H2, an underline-ish style:

Alt-H1
======

Alt-H2
------

Emphasis, aka italics, with *asterisks* or _underscores_.

Strong emphasis, aka bold, with **asterisks** or __underscores__.

Combined emphasis with **asterisks and _underscores_**.

Strikethrough uses two tildes. ~~Scratch this.~~

# Lists

1. First ordered list item
2. Another item
  * Unordered sub-list. 
1. Actual numbers don't matter, just that it's a number
  1. Ordered sub-list
4. And another item.

    You can have properly indented paragraphs within list items. Notice the blank line above, and the leading spaces (at least one, but we'll use three here to also align the raw Markdown).

    To have a line break without a paragraph, you will need to use two trailing spaces.  
    Note that this line is separate, but within the same paragraph.  
    (This is contrary to the typical GFM line break behaviour, where trailing spaces are not required.)

* Unordered list can use asterisks
- Or minuses
+ Or pluses

# Links 
[I'm an inline-style link](https://www.google.com)

[I'm an inline-style link with title](https://www.google.com "Google's Homepage")

[I'm a reference-style link][Arbitrary case-insensitive reference text]

[I'm a relative reference to a repository file](../blob/master/LICENSE)

[You can use numbers for reference-style link definitions][1]

Or leave it empty and use the [link text itself].

URLs and URLs in angle brackets will automatically get turned into links. 
http://www.example.com or <http://www.example.com> and sometimes 
example.com (but not on Github, for example).

Some text to show that the reference links can follow later.

[arbitrary case-insensitive reference text]: https://www.mozilla.org
[1]: http://slashdot.org
[link text itself]: http://www.reddit.com

# Images
Here's our logo (hover to see the title text):

Inline-style: 
![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")

Reference-style: 
![alt text][logo]

[logo]: https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 2"

# Code
Inline `code` has `back-ticks around` it.
 
You can have blocks of code too, just use ``` and ``` on new lines.


# Tables
Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the 
raw Markdown line up prettily. You can also use inline Markdown.

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3

# Quotes
> Blockquotes are very handy in email to emulate reply text.
> This line is part of the same quote.

Quote break.

> This is a very long line that will still be quoted properly when it wraps. Oh boy let's keep writing to make sure this is long enough to actually wrap for everyone. Oh, you can *put* **Markdown** into a blockquote. 

# Breakes
Three or more...

---

Hyphens

***

Asterisks

___

Underscores
```