The following examples should show you how to setup the files. The goal is the select the correct layout for use with `DocumentView`.

## Available Layouts for DocumentView
There will be improvements to both the classes in the future; but for now there are pros and cons for using each.

###StringDocumentLayout
#####► `DocumentView.PLAIN_TEXT`
- [ ] Spannable support
- [ ] RTL support
- [x] Plain text optimizations
- [x] Auto-hyphenation

###SpannedDocumentLayout 
#####► `DocumentView.FORMATTED_TEXT`
- [x] Spannable support
- [x] RTL support
- [ ] Plain text optimizations
- [ ] Auto-hyphenation