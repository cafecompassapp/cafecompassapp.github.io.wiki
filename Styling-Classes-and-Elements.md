This is a list of all the classes and tags that can be used for styling.

**HTML tags(s):** Use this tag. Where multiple tags are specified, use all tags, with the tags on the left at the top of the hierarchy and the tags on the right at the bottom of the hierarchy

**CSS class(es):** Use this class / use all of these classes in conjunction with the HTML tag

**Material design element:** Material design element/typography/any other documented style

**Result:** What it looks like


HTML tag(s) | CSS class(es) | Material design element | Result | Notes
------------|---------------|-------------------------|--------|------
p | | body text 1 | Normal body text
p | .medium | body text 2 | Slightly darker body text
p strong | | | Bold text
p em | | | Italic text
p strong em | | | Bold, Italic text
p | .secondary | Secondary Text | Lighter coloured text | 
p | .hint | Hint and disabled text, icons | Very light coloured text
h1 | | Display 4 | 1st level heading | Use for headlines
h2 | | Display 3 | 2nd level heading | Use for subtitles on headlines
h3 | | Display 2 | 3rd level heading | Use for page titles (e.g. on blog posts)
h4 | | Display 1 | 4th level heading | Use for headings within text
figure figcaption | | Caption | A caption below the figure | Use the `<figure>` tag, and inside place images/drawings, followed by a `<figcaption>` (a caption)
a | | | Link | Specify `title="Destination page full title"` attribute
a | button button-flat | Flat button | Simple text button | Use the `href` attribute to specify button click action
a | button button-raised | Raised button | Button with background | Use the `href` attribute to specify button click action
a | button button-flat button-disabled | Disabled Flat button | Simple text button | Disabled tag is usually added via JS rather than hard-coded
a | button button-raised button-disabled | Disabled Raised button | Button with background | Disabled tag is usually added via JS rather than hard-coded
time | | | Human-readable time/date | Use at the start of articles
hr | | Divider | Horizontal dividing rule |