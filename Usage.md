# Using the AMC Activities Shortcode

## ... a bit about shortcodes ...

WordPress defines a **shortcode** as follows:

> A **shortcode** lets you do nifty things with very little effort. Think of a **shortcode** as a *shortcut* to add features to your website that would normally require lots of complicated computer code and technical ability.

A shortcode is a special string enclosed in square brackets `[]` that tells WordPress to replace the shortcode with content whenever the page is loaded. 

A shortcode can be a simple shortcode, comprised of the **shortcode name** enclosed in square brackets

`[sitemap]`

or a shortcode can be complex, consisting of the **shortcode name** *and* a set of *mandatory* and/or *optional* parameters

`[instagram url=https://instagram.com/username width=320]`

Here the shortcode is `instagram` and the shortcode accepts both mandatory (`url=<link>`) and optional (`width=<width>`) parameters.

A shortcode *parameter* consists of `keyword=value` strings enclosed in the square brackets *after* the shortcode name. The parameter

`url=https://instagram.com/username` 

tells the shortcode to retrieve the Instagram feed from the specific user's URL.

Shortcodes cannot just be placed randomly on a page or post. Using the new [WordPress Block Editor](https://wordpress.com/support/wordpress-editor/), you need to add a **Shortcode** block to the page or post. If you try to include a shortcode in a simple text block, WordPress will generally ignore it and treat it as common text.

If you are using page builders like Elementor or Beaver Builder, you will find **shortcode** elements to add to a page.

We won't try to document the myriad of methods to **add shortcodes** to a site. Suffice to say that *this* shortcode can be added wherever shortcodes are supported.

## The AMC Activities Shortcode

The ***AMC Activities Shortcode*** can be used on any page or post where shortcodes are supported. The shortcode is a complex shortcode with both mandatory (**chapter**) and optional (**committee, activity, display, & limit**) parameters.

The shortcode is `[amc_activities]` and supports multiple parameters as follows:

```

[amc_activities chapter=xx committee=xx activity=xx display=short|long limit=xx]

```

The shortcode accepts the following parameters: 

* **chapter** - *Mandatory/Required*. The Chapter ID used to filter the events (e.g. **chapter=2** is the Boston Chapter)
* **committee** - Optional. The Committee ID used to filter the events (e.g. **commitee=10** is the Hiking Committee)
* **activity** - Optional. The Activity ID used to filter the events (e.g. **activity=23** is the Snowshoeing Activity)
* **limit** - Optional, default = 0 (unlimited). The number of upcoming events to display.
* **display** - Optional, either *short* or *long*, default = *short*.  

See [[Activity Codes]] for the list of the valid chapter, committee, and activity codes/IDs.

The following forms are valid:

`[amc_activities chapter=2]` - all Boston Chapter activities

`[amc_activities chapter=2 committee=36]` - all Boston Chapter, Paddling Committee activities

`[amc_activities chapter=2 activites=13]` - all Boston Chapter, Paddling Activites (regardless of Committee)

`[amc_activities chapter=2 committee=36 activities=15 limit=5]` - next 5 events from Boston Chapter, Paddling Committee, Sea Kayak activities

`[amc_activities chapter=2 committee=36 activities=15 limit=10 dispay=long]` - next 10 events from Boston Chapter, Paddling Committee, Sea Kayak activities displayed in `long` format

## Note

The AMC XML API only allows you to retrieve future events. The API does not accept a *from* date or other start qualifiers. The API cannot query for past events. The API will always return events in date order with the *nearest* events first followed by the remaining events in order of start date.

The AMC Activities Shortcode can *only* return upcoming (future) events from *today's date* limited by the number of events to return (`limit=<xx>`)


## Inserting the Shortcode

If you are using the new WordPress block editor, search for the shortcode block and insert it into your page or post. Add the shortcode to the block so that it looks like this:


[[https://github.com/marty-graybirch/amc-actdb-shortcode/blob/master/assets/img/AddShortCode.png|alt=Insert Shortcode Block]]
