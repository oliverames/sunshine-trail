# Technical notes

How the site is built, hosted and tested, and the smaller design decisions. Back to the [README](../README.md).

## Technical Implementation

### Built With
- **HTML5** with semantic structure (clear H1, H2, H3 hierarchy)
- **Leaflet.js** for mapping with marker clustering
- **CSS3** animations and transitions
- **Vanilla JavaScript** for all interactions
- **HTTPS** for security

### Responsive Design
- Mobile optimized, tablet optimized, responsive
- Sidebar repositions below map on narrow screens
- All Easter eggs work on touch devices (tap instead of hover), these features are available on mobile, just in different locations
- Touch events (touchstart, touchend) implemented alongside click handlers for full mobile compatibility
- Safe area concept ensures markers aren't hidden under UI elements
- Adaptive zoom levels based on viewport size

**Single Source of Truth for Breakpoints**
I got tired of hunting down hardcoded "768" values scattered throughout the code whenever I needed to adjust responsive behavior. So I created a `Viewport` utility object that serves as the single source of truth for all responsive checks. Instead of writing `window.innerWidth <= 768` everywhere, I now call `Viewport.isMobile()`. The actual breakpoint values live in `APP_CONFIG`, and there are matching CSS custom properties so the JavaScript and CSS always agree. It's a small thing, but it makes the code so much easier to maintain, change a breakpoint in one place and it updates everywhere.

### Privacy
The map asks for location only when a visitor chooses a location-aware map action. The signup prototype does not request location access, transmit form values, or store them.

### Making It Look Good When You Share It

The Open Graph and Twitter metadata label this as an independent campaign concept and identify Oliver Ames as the author.

I also added some structured data (JSON-LD) that helps search engines understand what the site is, basically telling them it's an interactive map experience connecting Vermont to North Carolina. Whether that actually helps with SEO, who knows, but it felt like the right thing to do.

### Hosting
- **GitHub Pages** with custom domain (thesunshinetrail.com)
- I purchased the custom domain, which is pretty cool, you can navigate to thesunshinetrail.com in any browser
- **Development workflow:** When I develop on my laptop, I'm not developing through GitHub Pages, I'm basically spooling up a local web development server and using that to test. Then when I feel like I've reached a good point, I push that up to GitHub and then GitHub renders the page for me so I can see

### Search Engine Optimization

The site implements comprehensive SEO best practices:

**Meta Tags**
- Descriptive title and meta description optimized for search
- Canonical URL to prevent duplicate content issues
- Geographic meta tags (geo.region, geo.placename, geo.position) for local search
- Mobile-friendly viewport configuration

**Open Graph & Twitter Cards**
- Open Graph and Twitter metadata for the independent concept
- Oliver Ames identified as the author
- No preview image is advertised until a cleared, correctly sized asset is available

**Structured Data (JSON-LD)**
- Schema.org WebSite, Person, WebPage, and TouristTrip types
- TouristTrip schema describing the road trip itinerary
- Proper entity relationships via @id references

**Technical SEO**
- Semantic HTML5 with proper heading hierarchy (H1 > H2 > H3)
- ARIA labels for accessibility and screen readers
- Descriptive alt text on images
- Clean URL structure

**Performance Factors**
- Resource preloading for critical assets
- DNS prefetch for external domains
- Lazy loading on below-fold images

---

## Additional Details Worth Mentioning

There are a bunch of smaller decisions I made throughout building this that I think show attention to detail:

### Protecting the Content
Since I'm pulling in brand assets, impact stories, and curated content, I wanted to make sure people couldn't just copy everything off the page. So I added some light copy protection, but I made sure it still lets users copy text they're typing into form fields, because that would be annoying otherwise.

### Making the Animations Feel Right
The snowfall effect uses one decorative canvas and a fixed pool of 250 reusable particles. It keeps the original snowflake glyphs, varied fall speeds, 50-flake opening burst, and continuous snowfall density. Animation frames stop immediately when snow is turned off or the tab is hidden. Returning to the tab resumes without catching up elapsed time. The remaining frozen image fades out through CSS, and reduced-motion preferences retain only the freeze overlay. Device tilt shares the active snowfall frame loop instead of running an idle wind loop. Desktop hover and mobile tap, hold, and close controls remain available.

### Keeping Buttons Consistent
The yellow call-to-action buttons (Get Itinerary, Preview Signup, Our Beers) use the signature wave effect on hover. I wanted them to feel consistent with each other and with Lawson's website.

### Little UX Things That Matter
- The "Zoom for detail" button stays visible until you actually interact with the zoom controls yourself, it doesn't disappear just because the map moved automatically
- On mobile, when you select a state filter, the page automatically scrolls up so you can see the map, otherwise you'd click something and nothing would seem to happen
- Only one popup can be open at a time, and when you close it, the map goes back to where you were before
- When you click a pin, the map centers on both the pin and the popup together, so you can actually see both

### Making Mobile Actually Work Well

I put a lot of effort into making the mobile experience feel native and intuitive rather than just "the desktop site shrunk down."

**The Map Shows the Route Right Away**
When you first load the page, the scenic road trip route is already displayed. I figured that's probably what most people are coming here for, so why make them hunt for it?

**Balanced Map and Content Split**
On mobile, the map takes up exactly half the screen. This way you can see both the map and the sidebar content without having to scroll back and forth constantly. It's a small thing but it makes a big difference.

**Search That Actually Works on a Phone**
When you tap the search button on mobile, the search input expands to fill the whole width of the map area. Trying to type into a tiny search box on a phone is frustrating, so I made it bigger.

**A Little Floating Arrow to Help Navigate**
There's a floating arrow button in the corner on mobile that helps you navigate the page. It points down when you're at the top (tap to scroll to content) and flips to point up when you're at the bottom (tap to scroll back to map). It even bounces a little to get your attention, and changes color when it's over the yellow Live Impact section so you can still see it.

**"Tap for More" Button When Map is Expanded**
When the map expands to show a popup or search results, the floating arrow transforms into a centered "Tap for More" button. This gives users an obvious way to collapse the map and see the rest of the page content. The button:
- Smoothly animates from the corner position to center-bottom
- Shows "Tap for More" text with a downward-pointing arrow (indicating "tap to see content below")
- Collapses the map when tapped and scrolls to the sidebar content
- Morphs back into the corner arrow button when the map collapses
- Uses the same wave text animation on hover as the "Our Beers" button, characters animate right-to-left with a subtle bounce
- Has a slightly translucent background (92% opacity) for visual polish
- Only appears after the map has expanded at least once (not visible on initial page load)
- Collapses back to the arrow when the user scrolls the sidebar (but not when scrolling/panning the map)

This transformation uses GPU-accelerated CSS animations (transforms and opacity only) for smooth 60fps performance even on older devices. The implementation includes full accessibility support with `aria-expanded`, `aria-controls`, live region announcements for screen readers, and keyboard navigation (Enter/Space).

**Scroll Indicator Test Coverage** (`tests/scroll-indicator.spec.ts`)
The "Tap for More" feature has comprehensive Playwright tests with video recording for animation review:
- Basic functionality tests (visibility on mobile, ARIA attributes)
- Map expansion transform tests (button morphing, arrow direction verification)
- Collapse behavior tests (clicking the button collapses map and scrolls)
- Keyboard accessibility tests (Enter and Space key support)
- Animation recording tests (full expand/collapse cycle captured on video)
- Screen reader accessibility tests (live region, accessible names)

**The Email Popup Goes Full Screen**
On mobile, when the email signup modal appears, it covers the whole screen. This keeps you focused on signing up without distractions.

**No Fake Hover States on Touch**
On phones, I removed the hover effects from the Live Impact buttons because they would trigger accidentally while scrolling. Instead, they respond to actual taps.

**The Beer Cans Animate When You See Them**
Since you can't hover on mobile, the beer cans image automatically does its little "come forward" animation when it scrolls into view. It's a nice way to draw attention to the CTA without requiring hover.

**Map Expands When You Need More Room**
This one's pretty cool, on mobile, when you tap a marker or open search, the map automatically expands to fill more of the screen so you have room to see the popup or search results. When you close the popup or dismiss search, it shrinks back down. When expanded, the scroll indicator transforms into a centered "Tap for More" button (described above), giving users an obvious exit point to collapse the map and explore the sidebar content.

### Some Technical Stuff Under the Hood

A few things that aren't visible but make the site work better:

- **Getting distances right**: When the site finds "the nearest location to you," it uses the Haversine formula rather than treating latitude and longitude like a flat grid.

- **Keeping things snappy**: Animations, timers, and event listeners are cleaned up when the visitor leaves the page.

- **Handling fast clicks**: Guards prevent state filters from firing twice or conflicting with each other.

- **Marker clustering that makes sense**: Individual markers begin appearing around city level, before a visitor has to zoom all the way to street level.

### Testing

I built out a pretty comprehensive test suite to make sure everything actually works. It covers all the main features, the password protection, the Easter eggs, map interactions, popups, search, filters, the email modal, the live metrics, basically everything.

And because responsive design is such a big part of this, I test across 15 different screen sizes: five mobile sizes (from iPhone SE all the way up to iPhone 14 Pro Max), four tablet sizes (iPad Mini through iPad Pro), and six desktop sizes (from small laptops up to ultrawide monitors).

GitHub Actions runs the maintained feature suites on a representative phone, tablet, and desktop profile for every change. The remaining viewport projects stay available for deeper local checks.

The tests verify that things like the route display, scroll indicator, search expansion, and hover states all work correctly at every breakpoint. It's probably overkill for a demo project, but I wanted to make sure it actually worked well everywhere.

**Test Quality Improvements**
I recently went through and cleaned up all the placeholder assertions in the test suite. You know those `expect(true).toBe(true)` patterns that developers sometimes write when they're in a hurry? I had a bunch of those. They were basically saying "the test ran without crashing" rather than actually verifying the behavior. I replaced them all with meaningful assertions, checking that elements are actually visible, that state changes happened correctly, that the page remains functional after interactions. The tests are much more useful now for catching actual regressions.
