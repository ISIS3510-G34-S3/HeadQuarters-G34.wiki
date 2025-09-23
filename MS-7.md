# Value Proposition
Our application offers the users a compact, easy to navigate portal where they can search for experiences and new, intimate, immersive travel options. However, the core of the unique value we propose is of social nature: the stablishment of a bidirectional channel of value exchange between peoples of different communities, demographies and cultures across the country. We offer a space in which tourism in Colombia can trascend the convenctional notion of simple travel to become an exchange of ideas, practical skills, lifestyles and traditions; We democratize the access to travel itself by proposing a dynamic which makes it more easily affordable, and we create a national network of knowledge which encourages respect, pluralism, discovery, and bonding.

## How do the smart features help us generate value?
The smart features, like personalized recommendations, dynamic pricing suggestions, and automated interest based notifications use analytics to match travelers and hosts more effectively. This generates value by:

* Increasing booking conversions, since travelers quickly find experiences that truly interest them.

* Supporting hosts with limited digital skills, because the system adapts their offers to what travelers are looking for.

* Building trust, as features like verified profiles and rating aggregation make it easier to choose safe, high-quality experiences.

* Driving retention, since every interaction feels more relevant and tailored, encouraging repeat use.

* Network building, since the tailored recommendations help people with similar interests connect with eachother


## How do the CAS (Context Aware System) features help us generate value?

The context-aware system (CAS) leverages device data (location, language, calendar, connectivity) to adapt the app experience in real time. This creates value by:

* Offering location-based discovery, where travelers see authentic nearby experiences instead of generic listings.

* Aligning availability with the user’s calendar and travel dates, reducing friction in planning.

* Supporting offline/low-connectivity modes, which is critical for rural Colombian communities where tourism happens.

* Adjusting recommendations to the traveler’s cultural or language preferences, making exchanges smoother and more inclusive.

* Together, CAS makes the app feel “aware” of the user’s context, reducing effort and making the exchange process more natural and trustworthy.

# UI/UX Design
## Color Palette
<img width="1918" height="298" alt="image" src="https://github.com/user-attachments/assets/98acea43-6ff3-4990-9cab-eb5ea9051e90" />

## Fonts
### Font Hierarchy
Titles: Inter Bold, 24-32sp, height 1.2 - Used for screen titles and major headings

Subtitles: Inter Medium, 16-18sp - Used for section headers and important text

Body Text: Inter Regular, 14-16sp - Used for descriptions and general content

Button Text: Inter SemiBold, 16sp - Used for interactive elements

Labels: Inter Medium, 12-14sp - Used for form labels and metadata

In Flutter:
The project uses Google Fonts with the Inter font family for a modern, clean aesthetic.

In Kotlin:
The proyect uses svg images as taken from the react files. It uses exactly the same icons seen on the mockup, and the files can be seen in the art/lucide in the proyect folders.


## Icons and Images

Consistent Icon Sizing: 24dp for standard icons, 32dp for feature icons

Color Harmony: Icons use the established color palette

Semantic Usage: Icons have clear meaning and proper accessibility labels

In Flutter:
The project uses Material Icons for consistency with Material Design 3

## UI prototype

[Link to Figma](https://www.figma.com/make/MrglYcx0LjDz8T6zyid2UZ/Travel-Experience-Matchmaking-App-Wireframe?fullscreen=1)

## Navigational patterns.

### Persistent Bottom Navigation
 * 4 Primary Tabs: Home, Map, Create, Profile.
 * Selected State: Forest green color for active tab.
 * Icons: Material icons with semantic meaning.
 * Badge Support: Ready for notifications/counters.

### Forward Navigation
* Tap Actions: Cards and buttons navigate to detail screens.
* Deep Linking: Support for direct links to experiences.
* Context Preservation: State maintained across navigation.
### Backward Navigation
* Android Back: Properly handles system back gesture.
* AppBar Back: Consistent back arrows in detail screens.
* Modal Dismissal: Swipe-to-dismiss for bottom sheets.

### Feed Navigation
* Home page feed: Continuous stream of scrollable content for navigation through exploration.

## Flutter & Kotlin implemented views
* [Flutter](https://github.com/ISIS3510-G34-S3/Flutter-G34)
* [Kotlin](https://github.com/ISIS3510-G34-S3/Kotlin-G34)