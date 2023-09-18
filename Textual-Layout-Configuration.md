Developing layout algorithms involves playing around with layout options. Setting the options using ELK's _Layout View_ or programmatically can be quite tedious. This is where the _Textual Layout View_ may come in handy. It allows specifying a layout algorithm alongside its layout options using a small DSL. It is also possible to specify a chain of layout algorithms, as seen on the right side of the following screenshot. Note that this only makes sense if the latter algorithms make use of the previously computed positions in some way.

  
![image](https://github.com/kieler/pragmatics/assets/6419799/78e1333b-ed4b-4738-96f6-94c4a194388d)

## Plugins

* `de.cau.cs.kieler.config.text`
* `de.cau.cs.kieler.config.text.ide`
* `de.cau.cs.kieler.config.text.ui`