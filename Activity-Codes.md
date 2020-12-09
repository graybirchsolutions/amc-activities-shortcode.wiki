# AMC Activity Database Codes

The following sets of codes can be used in the amc_activities shortcode

## Chapter & Committee Codes

The following table lists AMC Chapters and Committees that are currently active.

Not all Chapters have the same number of Committees and there are similar activities in different chapters in different Committees.
For example, Boston Chapter has a Paddling Committee that covers sea kayaking, whitewater, and flatwater paddling while Connecticut Chapter has separate Whitewater and Flatwater Committees and Narragansett has a distinct Sea Kayak Committee.

Some Committees may overlap. For example, Berkshire lists both a Canoe & Kayak Committee and a Paddling Committee. This may be due to out-of-date data in the Activities Database, but you'll have to familiarize yourself with how your Chapter or Committee registers their events in order to pull them correctly from the database.

|Chapter Name|Chapter ID|Committee Name|Committee ID|
|------------|----------|--------------|------------|
|Berkshire (MA)|1|Bicycling|05|
|||Canoe & Kayak|07|
|||Conservation|11|
|||Education|14|
|||Family|16|
|||Membership|29|
|||Mountaineering|31|
|||Noble View|33|
|||Paddling|36|
|||Trails|47|
|||Young Members|48|
|||Appalachian Trail|52|
|||Outings|54|
|||Outings: Tuesday Hiking|54|
|||Executive Committee|56|
|||Tuesday Hiking|61|
|Boston (MA)|2|Bicycle|05|
|||Conservation|11|
|||Education|14|
|||Family Outings|16|
|||Forty +|19|
|||Local Walks/Hikes|26|
|||Membership|29|
|||Mountaineering|31|
|||Music|32|
|||Paddling|36|
|||Ski|42|
|||Trails|47|
|||Young Members|48|
|||Windsurfing|50|
|||INTRO|55|
|||Executive Committee|56|
|||Hiking/Backpacking|60|
|Connecticut|3|Bicycling|05|
|||Conservation|11|
|||East of the River|13|
|||Education|14|
|||Excursions|15|
|||Family|16|
|||Flatwater|18|
|||Excursions|20|
|||Membership|29|
|||Mountaineering|31|
|||Northwest Camp|35|
|||Programs|37|
|||Skiing|42|
|||Trails|47|
|||Young Members|48|
|||Whitewater|49|
|||Fairfield County|53|
|||Executive Committee|56|
|Delaware Valley (PA)|4|Backpacking|04|
|||Bicycling|05|
|||Canoeing|06|
|||Conservation|11|
|||Family|16|
|||Hiking|20|
|||Leadership|24|
|||Lehigh Valley Group|25|
|||Meetings|28|
|||Skiing|42|
|||Socials|43|
|||Trailwork|47|
|||Young Members|48|
|||Executive Committee|56|
|||Mohican|62|
|Maine|5|Bicycling|05|
|||Conservation|11|
|||Family Resources|16|
|||Meetings|28|
|||Paddling|36|
|||Skiing|42|
|||Trails|47|
|||Young Members|48|
|||Outings|54|
|||Executive Committee|56|
|||MWI|75|
|Mohawk Hudson (NY)|6|Conservation|11|
|||Programs|37|
|||Trails|47|
|||Young Members|48|
|||Outings|54|
|Narragansett (RI)|7|Activities|02|
|||Bicycling|05|
|||Technical Climbing|09|
|||Conservation|11|
|||Family Outings|16|
|||Paddling: Flatwater|18|
|||Local Hikes|20|
|||Leadership|24|
|||Membership|29|
|||Northern Hikes|34|
|||Paddling: Sea Kayaking|39|
|||Ski|42|
|||Trails|47|
|||Young Members|48|
|||Executive Committee|56|
|New Hampshire|8|Bicycling|05|
|||Conservation|11|
|||Excursions|15|
|||Mountaineering|31|
|||Paddling|36|
|||Programs|37|
|||Skiing|42|
|||Trails|47|
|||Young Members|48|
|||Executive Committee|56|
|||Walks & Short Hikes|59|
|||YOP|64|
|NY/NJ|9|Backpacking|04|
|||Bicycling|05|
|||Canoe and Kayak|07|
|||Climbing|09|
|||Communications|10|
|||Conservation|11|
|||Family|16|
|||Fire Island|17|
|||Hiking|20|
|||Hospitality|21|
|||Leadership|24|
|||Membership|29|
|||Programs|37|
|||Skiing|42|
|||Softball|44|
|||Trails|47|
|||Young Members|48|
|||Walks and Outings|57|
|||Sailing|58|
|||Mohican|62|
|||Wilderness First Aid|63|
|||Chapter Youth Programs|73|
|||Public Relations|74|
|||Nominating|79|
|||Harriman Program|81|
|Southeastern MA|10|Biking|05|
|||Cape Hikes|08|
|||Conservation|11|
|||Education|14|
|||Hiking|20|
|||Paddling|36|
|||Skiing|42|
|||Socials|43|
|||Trails|47|
|||Executive Committee|56|
|Potomac|11|Backpacking|04|
|||Biking|05|
|||Conservation|11|
|||Education|14|
|||Family|16|
|||Hiking|20|
|||Paddling|36|
|||Skiing|42|
|||Social|43|
|||Special Events|46|
|||Trails|47|
|||Young Members|48|
|||Executive Committee|56|
|Worcester (MA)|12|Backpacking|04|
|||Biking|05|
|||Conservation|11|
|||Families|16|
|||Hiking|20|
|||Paddling|36|
|||Programs|37|
|||Skiing|42|
|||Social|43|
|||Special Events|46|
|||Trails|47|
|||Young Members|48|
|||Executive Committee|56|
|||Climbing/Mountaineering|77|
|AMC Staff|13|Conservation|11|
|||Trails|47|
|||YOP|64|
|||Special Events|66|
|||Destination Programs|67|
|||Boston Volunteers|68|
|||Pinkham Volunteers|69|
|||North Country Volunteers|72|
|AMC Adventure Travel|14|AMC Adventure Travel|71|
|Volunteer-led Camps and Cabins|16|Knubble Bay Camp/Beal Island|70|
|||August Camp|82|
|||Cold River Camp|83|
|||Echo Lake Camp|84|
|||Harvard Cabin|85|
|||Ponkapoag Camp|86|
|||Three Mile Island Camp|87|

## Activity Codes

Activity Codes identify the type of activity. 

A single Committee may run events using different Activity Codes. For example, the Paddling Committee might run Whitewater, Flatwater, and Sea Kayak trips. Using Chapter + Committee + Activity Code in the shortcode parameters allows the user to select only those Committee events in a single Activity category. Using Chapter + Committee *without* the Activity Code in the shortcode will return all activity types registered for the Committee.

A single Activity Code may be in use across multiple Committees. For example, Paddling trips may be run by the Paddling Committee, the Young Members Committee, and the Families Committee. Using just the Chapter + Activity Code in the shortcode will show all events in a specific category across multiple Committees.


|Activity Name|Activity Code|
|-------------|-------------|
|Backpacking|1|
|Bicycling|2|
|Bicycling - Evening|3|
|Bicycling - Mountain|4|
|Bicycling - Road|5|
|Bicycling - Touring|6|
|Birdwatching|74|
|Camping|30|
|Climbing/Mountaineering|7|
|Conservation|8|
|Construction|42|
|Critical Treasure|41|
|Cultural|66|
|Education|46|
|First Aid|9|
|Fly Fishing|63|
|Hiking|10|
|Ice Skating|39|
|Instructio n|11|
|Leadership|48|
|Leadership - Camps|49|
|Leadership - Chapter|50|
|Leadership - Committee|51|
|LeadershipTraining|12|
|Meetings|32|
|Music|40|
|Naturalist|69|
|OfficeWork|52|
|Paddling|13|
|Paddling - Canoeing|31|
|Paddling - Flatwater|14|
|Paddling - Rafting|34|
|Paddling - SeaKayaking|15|
|Paddling - SUP|72|
|Paddling - Whitewater|16|
|Photography|29|
|Programs - Presenting|53|
|Rock Climbing|67|
|Running|68|
|Sailing|17|
|Skiing|18|
|Skiing - CrossCountry|19|
|Skiing - Downhill|20|
|Skiing - Telemark|21|
|Sledding|22|
|Snowshoeing|23|
|Social Events|24|
|Softball|25|
|Special Events|54|
|Specialty Skills|55|
|Training|57|
|TripLeading|58|
|TripLeading - Camps|59|
|TripLeading - Chapter|60|
|TripLeading - MajorExcursions|61|
|Walks|27|
|Windsurfing|28|
|Yoga|62|

