# ub_layout.js - viewport layout manager

## USAGE
`<script src="http://www.zenucom.com/ub_layout.js"></script>`

## HTML
Box model html elements can be laid out to occupy a percentage of the viewport from their top left corner to towards the bottom right of the viewport.

To use the feature just add the attribute "scrollable" to the element. eg

`<div scrollable>...</div>`

## OPTIONS
`ubScrollHeight="n"` n is the percentage of the screen to the bottom of the screen to be used (default 100)

`ubScrollWidth="n"` n is the percentage of the screen to the right hand edge to be used (default 100)

## TABLES
One of the main motivations for ub_layout.js was to make scrollable tables. Absent since Mozilla dropped support for the fixed height and overflow attributes in tbody.

To make a scrollable table use the thead, tbody, and tfoot sections.

``<table scrollable>`
  `<caption>...</caption>`
  `<thead><tr><th>TITLE</th></tr></thead>`
  `<tbody><tr><td>DATA</td></tr>`
    `... lots more rows`
    `</tbody>`
  `<tfoot><tr><th>FOOTER/TOTAL ETC</th></tr></tfoot>`
  `</table>``

Note that unlike the standard ub_layout.js does not require tfoot before tbody.

## OTHER FUNCTIONS
1. Node sorting (typically, not not necessarily table rows).
2. Table row searching
3. Summing table rows and columns
4. Reverse order tables
5. Print tables correctly

## EXAMPLES
A simple test to show ub_layout.js at work:

`<div style="display: inline-block; border: 1px solid red" scrollable ubScrollHeight="50" ubScrollWidth="50">some content</div>`
`<div style="display: inline-block; border: 1px solid blue" scrollable ubScrollHeight="50">some content</div>`
`<div style="display: inline-block; border: 1px solid green" scrollable ubScrollWidth="50">some content</div>`
`<div style="display: inline-block; border: 1px solid black" scrollable>some content</div>`

