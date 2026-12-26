# Features

Everything the site does, from the header Easter eggs to the signup prototype. Back to the [README](../README.md).

## Features

### Header Interactions

There are essentially three Easter eggs in the header. These features are available on desktop and mobile, though they appear in different locations on mobile.

**The Sunshine Text**
Hovering over the word "Sunshine" generates beautiful sun rays that shoot out and cover the entire page. As the user moves their mouse, the center point of the sun kind of moves, creating a dynamic, full-viewport god ray effect.

**HDR Display Support:** On modern browsers with HDR-capable displays, the animation can push brightness beyond standard dynamic range. The brightest part of the "sun," directly under the mouse cursor, can use more of the display's peak brightness.

**The Sip of Sunshine Logo**
The famous Lawson's sun logo rotates very slowly by default. Users can:
- **Spin it** with a finger or mouse
- The sun has momentum, so it spins quickly and gradually slows down
- **Click it** to trigger a playful burst of sun, beer, ice cube, smiley face, and rainbow emoji

The rainbow emoji was intentionally included because I do think that Lawson's cares about DEI and LGBTQ+ rights, so I've included that there.

**Technical Note on the Fidget Sun:** The site has separate fidget suns in the header, password page, and modal. They share the same visual language and emoji vocabulary, while each interaction is tested in its actual page context.

**Cold Beer Text**
Hovering over "Cold Beer" triggers two effects:
- The whole page kind of gets this light blue filter over it
- Snow begins to fall across the page
- When you hover off of it, it goes away and kind of fades out

This connects to Lawson's "chain of freshness" brand promise, which emphasizes beer kept cold from brewing until it reaches the customer. The thaw effect takes 2.5 seconds to complete, with no new snowflakes appearing during the fade.

**Mobile Wind Effect:** On mobile devices, tilting the phone creates a "wind" effect. Smaller flakes drift more than larger ones, creating a playful physics simulation that rewards exploration.

**Snow Close Button (Mobile):** On mobile, a close button appears in the corner so visitors can dismiss the snowfall effect with a tap.

### Easter Egg Philosophy

All of the Easter eggs I've included in the site are not designed to get in the way. In fact, if you don't go looking for them, you might never find them. But they're all playing off different aspects of the brand.

Discovering things like "I can spin the sun" or "I can click it and little emojis fly out of it", that's a really fun little animation. That's a little bit of whimsy that you don't see on a lot of sites. But if you're just coming to this site to get the road trip map or whatever you want to do here, those things are not going to get in the way. They're somewhat hidden. That's the whole point of them being Easter eggs.

### Map Interface

**Modern Design Language**
I've tried to use modern design language. The sidebar is floating, with the map actually showing underneath the sidebar. So the sidebar is floating on top of the map.

**Custom Controls**
- Plus/minus zoom buttons use custom iconography SVGs pulled from the Lawson's website
- Search button matches the same design language
- "Zoom in for more detail" button features a pulsing or breathing yellow border that kind of breathes in and out, it's telling the user what they should do

**Location-Aware Zooming**
The page does not request location on load. If a visitor chooses the "zoom in for more detail" action, the browser can request location access and use it in the page to find the nearest mapped spot. The coordinates are not sent to this project.

After location has been granted, the plus button can guide later zoom steps toward that area instead of the geographic center of the full route.

**Search Functionality**
The search button allows you to search for any of the locations on the map. It displays them in a little list that matches the design language elsewhere on the site. Then you can click one and it'll zoom into the map to that location and open up the pin information about that location.

**Clustered Markers**
Since there are so many locations, I made these little pillboxes that contain the icons of each different type of business so that on zoom out, you weren't getting a bunch of icons overlapping each other. The pillboxes show:
- Icons for each category type present in that area
- How many of those types of locations are there (visible in the map key)
- Hover animation with the signature wave effect (see Visual Identity above)

**Clicking Clusters**
If I click on one of the pillboxes with all the locations, it'll zoom in to show me those locations. It'll zoom in as deep as it needs to to show those locations.

**Sidebar Scrolling**
The sidebar scrolls independently of the map. When you're on mobile, it scrolls just like you'd expect.

### Location Popups

Clicking any marker opens a popup showing:
- **Category tag** (e.g., "Community Partner")
- **Name** of the location
- **Description** with information about it
- **Google Maps link** styled in Lawson's sunshine gold with underline, brings you to navigation to their location
- **Learn More button** and **Donate button** that go to the respective pages on that community partner's website
- **Close button**

**Smart State Management**
There's interesting logic built in here: when you close the popup, the map actually goes back to the previous perspective before you opened the popup. I'm trying to make it super easy for folks to use and make the map and pins follow the kind of behavior you'd expect on a site like this.

**Image Sourcing**
The prototype mixes stock photography with images found on organization websites. The current project has received approval, but that approval does not give anyone else permission to republish the images. The source inventory remains useful for tracing where each image came from; see [RIGHTS.md](../RIGHTS.md).

### Filter by Category

Eight filterable categories with Lawson's iconography:

| Category | Icon Source | Notes |
|----------|-------------|-------|
| Breweries | Lawson's purple brewery icon | Custom SVG from Lawson's site |
| Tasting Rooms | Sun icon | There's technically one tasting room, the HQ |
| Retailers | Two giant brewing tanks icon | Custom Lawson's SVG |
| Bars & Restaurants | Blue brewing tank with heart | Custom Lawson's SVG |
| Trails | Hiker icon | From Noun Project, uses Lawson's official green |
| River Put-Ins | Kayak icon | Uses Lawson's official blue |
| Community Partners | Lawson's logo | Organizations they donate to and partner with |
| DC Fast Chargers | Recycling icon with hop | That's a beer hop in the center |

**DC Fast Chargers Behavior**
The DC Fast Chargers shows as a category, but you can't select it until you've selected to see the road trip route.

**Hover States**
These buttons all work, and they have a hover state as you move over them.

**Loading Feedback**
When you toggle a filter, the checkbox is replaced with a loading spinner while the map updates, giving users immediate feedback that their action is being processed. This small detail prevents the confusion of wondering if the click registered.

**Community Partners by State**
Right underneath the categories, you can click "community partners by state" with options for: Vermont, New Hampshire, Maine, Massachusetts, Rhode Island, Connecticut, New York, New Jersey, Pennsylvania, Virginia, North Carolina.

When you mouse over these, you get the signature wave effect. When you click one of them, the map will zoom in to fit that view so you can see all of those locations in your state. As you click different ones, the map will zoom and pan and move around to the different locations. You can still click on them and learn about any of the individual ones in the popups and close those.

### Product Advertisement Section

Underneath the filters, I've put an example of a little advertisement spot. I found a PNG on their website of three of their [beers], and when you mouse over them they kind of come forward a little bit and add a drop shadow underneath. Clicking that will bring you to the correct page on the website.

Underneath that it says: **"Have a sip and learn more about our finest and freshest signature liquids, limited releases and taproom regulars"** with an **"Our Beers" button**.

### Illustrative Impact Widget

Four prototype metrics:
- **Modeled Dollars Raised**
- **Modeled Solar Generated**
- **B Impact Score**, linked to Lawson's B Corp listing
- **Nonprofits Supported**

**How the model works:**
I used published giving and solar figures as starting points, then modeled later values. The donations model assumes roughly 5% annual growth.

These are projections, not live reporting. The site says that directly. A production version would need approved source data and a real reporting feed.

I wanted it to feel live. That's why you can see it ticking up in real time.

**Visual Indicators**
The pulsing dot gives the section motion, while the heading and note identify the figures as illustrative.

**Why No Wave Effect Here**
These are the only buttons without the signature wave effect because the numbers already animate.

**Hover Interaction**
On desktop, the impact buttons lift slightly on hover instead of scaling.

**Semantic Structure**
The section uses the same heading hierarchy as the rest of the page.

### The Sunshine Trail Route

**Scenic Road Trip**
The Sunshine Trail Route is basically a road trip I put together from Asheville, North Carolina to Waitsfield, Vermont via some very scenic routes:
- **Blue Ridge Parkway** (469 miles)
- **Skyline Drive** (105 miles)
- **I-81 and US-7 Connector**
- **Vermont Route 100**

There's a little key that pops down showing the different sections of the trip with mileage.

**Making the Route Actually Follow the Roads**
I put in about 85 waypoints along the route so the line actually follows the scenic roads rather than cutting straight across the mountains. The Blue Ridge Parkway and Skyline Drive sections needed the most detail because they're so windy. And Vermont Route 100, I made sure the route follows that iconic scenic byway through the Green Mountains rather than defaulting to I-89 or something faster but boring.

**UX Consideration**
One of the things I was having trouble with is that when you click "show route on map, " it takes a second for it to load. It feels like the page hangs during that time.

Solution: I'm actually rendering a spinner, then toggling show route on map. Once that job has completed, the spinner goes away and the checkbox is checked. This gives the user the impression that something is happening. I'm really trying to make UX across this site that gives feedback to the user and kind of teaches them how to use it without having to show them.

**Route Display Behavior**
If I click "show route on map, " it will zoom the map out so that the map and trail fit within my viewport window. The route properly ends at Lawson's HQ in Waitsfield (not Stowe), emphasizing the destination.

**DC Fast Chargers**
When you click the "show route on map" button, you actually get an additional category displayed on the map: DC fast chargers along this route. I've put in a DC fast charger every 100 miles to 200 miles along the route. This is all part of the Green Promise of Lawson's.

### Signup Prototype Modal

**Trigger Points**
When you click "show route on map, " you also get a button underneath the key for the roadways that says "Get Itinerary." That pops up a window or a little modal, the rest of the site kind of dims and then this modal comes to the front.

What's really cool is if the user doesn't click "Get Itinerary" after about 30 seconds, this popup will come up anyway. This is part of an effective inbound strategy. The timer is visibility-aware, it pauses when the browser tab is in the background and resumes when the user returns, ensuring the popup appears at the right moment in the user's actual experience.

The modal is a user interface prototype. It does not join a newsletter, send an itinerary, store form values, request location access, or transmit submitted information. It includes:
- The interactive Lawson's sun (spin it, click it for emojis, same behavior as the header sun)
- Headline: **"Preview the Road Trip Signup"**
- A plain note that the form does not send or save information
- **Your Name** field
- **Your Email** field
- A manual town or city field for previewing a local-content option

**Call to Action**
The **"Preview Signup"** button uses the signature wave effect and confirms that nothing was sent or stored.

**Privacy Note**
The modal repeats that no signup occurs and nothing is transmitted.

There's also a close button that will hide the modal.

### About This Trail Section

At the end of the sidebar, there's an "About This Trail" section:

> "The Sunshine Trail celebrates the shared culture of mountain communities along the East Coast. From the Green Mountains of Vermont to the Blue Ridge of North Carolina, every spot on this map represents our commitment to quality, community, and the great outdoors."

### Footer

The sidebar has a simple footer with:
- The official Lawson's Finest logo
- "Visit lawsonsfinest.com" link (click to go to their website)
- Disclaimer: "This is a demonstration project not operated by or affiliated with Lawson's Finest Liquids"
- Copyright with my name
