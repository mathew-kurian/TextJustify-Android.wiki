The following examples should show you how to setup the files. The goal is the select the correct layout for use with `DocumentView`.

## Available Layouts for DocumentView
There will be improvements to both the classes in the future; but for now there are pros and cons for using each.

###DocumentLayout
- [ ] Spannable support
- [ ] RTL support
- [x] Plain text optimizations
- [x] Auto-hyphenation

###SpannedDocumentLayout
- [x] Spannable support
- [x] RTL support
- [ ] Plain text optimizations
- [ ] Auto-hyphenation

## Required Files / Packages
The following files are to be copied into your application for full functionality.

- **`com.bluejamesbond.text.hypen`**
    - `Hyphenator.java`
    - `HyphenPattern.java`
- **`com.bluejamesbond.text.style`**
    - `CenterSpan.java`
    - `Direction.java`
    - `DirectionSpan.java`
    - `JustifiedSpan.java`
    - `LeftSpan.java`
    - `RightSpan.java`
    - `TextAlignment.java`
    - `TextAlignmentSpan.java`
- **`com.bluejamesbond.text`**
    - `Console.java`
    - `DocumentLayout.java`
    - `DocumentView.java`
    - `SpannedDocumentLayout.java`
    - `Styled.java`

## Optional Files / Packages
The following files are optional and are primarily used by the demo application.

- **`com.bluejamesbond.text.demo.helper`**
    - `ArticleBuilder.java`
    - `FontsOverride.java`
    - `MyLeadingMarginSpan2.java`
    - `MyQuoteSpan.java`
    - `TestActivity.java`
    - `Utils.java`
    - `TestList.java` - ***EntryPoint***
- **`com.bluejamesbond.text.demo.test`**
    - `ChineseCharacterTest.java`
    - `FormattedTextTest.java`
    - `LeadingMarginSpan2Test.java`
    - `LineBreakTest.java`
    - `PlainTextTest.java`
    - `QuoteSpanTest.java`
    - `RTLTest.java`


