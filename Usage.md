# Using the AMC Activities Shortcode
The AMC Activities Shortcode can be used in any page or post where shortcodes are supported.

A shortcode is a text snippet that tells WordPress to replace the code with content whenever the page is rendered.

If you are using the new WordPress block editor, search for the shortcode block and insert it into your page or post. Add the shortcode to the block so that it looks like this:

```

[amc-actdb-shortcode chapter=xx committee=xx activity=xx display=short|long limit=xx]

```

The text `amc-actdb-shortcode` is the shortcode itself. The rest of the text contains optional parameters to tell the shortcode what events to retrieve and how to display them.

* **chapter** - Required. The Chapter ID used to filter the events (e.g. 2 = Boston Chapter)
* **committee** - Optional. The Committee ID used to filter the events (e.g. 10 = Hiking Committee)
* **activity** - Optional. The Activity ID used to filter the events (e.g. 23 = Snowshoeing)
* **limit** - Optional, default = 10. The number of upcoming events to display.
* **display** - Optional, either *short* or *long*, default = *short*.  
