##DocumentView
extends **View**
###Class Overview
Displays static text to user. Similar to `TextView` but provides additional features to support text-justification and auto-hyphenation.

#####Java
```java
DocumentView documentView = new DocumentView(this, DocumentView.PLAIN_TEXT);
```

#####XML
```xml
<com.text.DocumentView
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"/>
```

####Constructors

| | Description |
| :------------:|:---------------|
|  | `DocumentView(Context context)` |
|  | `DocumentView(Context context, AttributeSet attrs)` |
|  | `DocumentView(Context context, AttributeSet attrs, int defStyle)` |
|  | `DocumentView(Context context, int type)`<br>Constructs a DocumentView with the speficied type |

####Static Variables
| Type                                  | Description |
| ------------:                         |:---------------|
| `final int`                           | `PLAIN_TEXT`<br>Optimized for simple/plain unformatted text (no support for `Spannable`). |
| `final int`                           | `FORMATTED_TEXT`<br>Enable support for `Spannable`. |

####Public Methods

| Return                                | Description |
| ------------:                         |:---------------|
| `void`                                | `setTextSize(float textSize)`<br>Set the internal `Paint` text size. |
| `void`                                | `setColor(int textColor)`<br>Set the internal `Paint` foreground color. |
| `void`                                | `setTypeface(Typeface typeface)`<br>Sets the typeface and style in which the text should be displayed. |
| `void`                                | `setText(CharSequence source)`<br>Set the content that needs to be displayed. |
| `CharSequence`                        | `getText()`<br>Return the text the this is displaying. |
| `DocumentLayout.LayoutParams`         | `getDocumentLayoutParams()`<br>Get the `LayoutParams` associated with this view. |
| `DocumentLayout`                      | `getLayout()`<br>Get the `DocumentLayout` associated with this view. |
