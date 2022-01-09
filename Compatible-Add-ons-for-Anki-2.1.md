Welcome to the Anki-redesign wiki / Compatibility list!
This list will help you find out if the add-on is compatible with Anki-redesign and to what extent. The compatibility key explaining exactly what each status color means can be found below along with the list. 😊 

![](https://img.shields.io/static/v1?label=&message=Perfect&color=success)
![](https://img.shields.io/static/v1?label=&message=Manual%20fix%20needed&color=important)
![](https://img.shields.io/static/v1?label=&message=Nope&color=critical)
![](https://img.shields.io/static/v1?label=&message=Not%20tested&color=inactive)


***

## Compatibility list:

| Title | Tested | Version | Status |
|-------|--------|---------|--------|
| [AnkiWebView Inspector](https://ankiweb.net/shared/info/31746032) | 09/01/2022 | 2.1.49 | ![](https://img.shields.io/static/v1?label=&message=Perfect&color=success)
| [Review Heatmap](https://ankiweb.net/shared/info/1771074083) | 09/01/2022 | 2.1.49 | ![](https://img.shields.io/static/v1?label=&message=Manual%20fix%20needed&color=important)
| [Large and Colorful Buttons](https://ankiweb.net/shared/info/1829090218) |  |  | ![](https://img.shields.io/static/v1?label=&message=Not%20tested&color=inactive)
| [Button Colours (Good, Again)](https://ankiweb.net/shared/info/2494384865) |  |  | ![](https://img.shields.io/static/v1?label=&message=Not%20tested&color=inactive)


***

## Fixes:
The fixes below has to be done on the respective addons source code in order to get the Anki-redesign add-on to work with it. This is mainly due to the author of the addon having misconfigured their code, introducing breaking changes to the default Anki code. Adding these fixes will not only fix the breaking changes, but also potentially make the said addon be more compatible with some other addons too.

<details>
<summary><strong>Review Heatmap</strong></summary>
  
```diff
# src/review_heatmap/views.py

def overviewRenderPage(self):
    """Replace original _renderPage()
    We use this instead of _table() in order to stay compatible
    with other add-ons
    (add-ons like more overview stats overwrite _table())
    TODO: consider using onProfileLoaded instead
    """
    # self is overview
    deck = self.mw.col.decks.current()
    self.sid = deck.get("sharedFrom")
    if self.sid:
        self.sidVer = deck.get("ver", None)
        shareLink = '<a class=smallLink href="review">Reviews and Updates</a>'
    else:
        shareLink = ""

    hmap = HeatmapCreator(config, whole=False)

    self.web.stdHtml(
        self._body
        % dict(
            deck=deck["name"],
            shareLink=shareLink,
            desc=self._desc(deck),
            table=self._table(),
            stats=hmap.generate(view="overview"),
        ),
        css=["overview.css"],
        js=["jquery.js", "overview.js"],
+       context=self,
    )
```
</details>