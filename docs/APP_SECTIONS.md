# App sections

## Technical Paper

The Technical Paper shows city, region, and precision codes between a backslash and a forward slash. **Download PDF** opens the IEEE-formatted edition. The web edition shows the intermediate calculations in **Worked example** under **Precision Wolo Code**.

Direct Wolo Code, coordinate and route links skip the first-run Info notice and automatic guide. Open Info to find the privacy policy or select **show guide**.

## Wolo Code Input View

Press Enter in the Wolo Code field to run Go. Shift+Enter inserts a line break.

**Input Mode Button** sits inside **Input Box** and shares the active text field's underline. The width stays steady while typing or switching modes. The button shows the current mode as an icon and opens **Input Mode Picker** in an animated arc above it. Hover, keyboard focus, and opening fill the button with the primary accent. In light mode, the **Input Mode Button** and the **Input Mode Picker** use accent icons at rest and white icons on the accent fill. **Input Mode Segments** extend from near the center button to the Wolo Code, Place Search, DIGIPIN, and Plus Code icons. Clicking or tapping a segment or icon selects its mode and focuses its input. Hover, keyboard focus, and selection fill the icon circle with the primary accent and strengthen the matching tint of its segment. The icons keep accessible names and hover tooltips. Escape returns focus to **Input Mode Button**. The code modes share a draft and recognize pasted code formats automatically.

**Search cities** in **Choose city or region** shows **Google Maps City Results** below registered matches when Google Places is available. Choosing a city outside the registry displays it in **Input City Hint** and replaces **Wolo Code Input** with **City Place Search Input**. It shows Google Places suggestions biased toward that city, using the same SearchBox as **Place Search Input**. Select a suggestion or use the **Wolo Code Proceed Button** to open results in Map View. Select a code mode in **Input Mode Picker** to return to the draft.

**Google Places Suggestions** use dark result rows below **City Place Search Input** and **Place Search Input** in dark mode, with a distinct hover or keyboard-selected row.

**Input City Status** appears below **Input City Hint** when the three words need a city or region. The city feedback and the instruction to choose a reference or enter the full code have their own lines and wrap on narrow screens. The **Wolo Code Proceed Button** dims and blocks taps and Enter until the code or reference changes. Holding it can decode using the GPS city center or an unambiguous match for the IP city and country. The **Location Wolo Label View** shows the detected city and the entered words. Wolo links and labels require a published reference. Static text hides the caret while editable fields such as **Wolo Code Input** retain it.

## View and map-source controls

In Wolo Code Input View, Saved sits next to Info on the left and the folded-map button sits next to Scan on the right. In Map View, the left button shows the Wolo Code mark and the map switcher on the right shows the next map source. The Google street map icon uses the primary accent (#69B7CF).

Tap **Switch map** to cycle forward through enabled map modes. Hold **Switch map** for half a second to cycle backward.

## Info

Tap **Info** to open the Info modal. Hold **Info** for half a second to show the icon guide directly in Wolo Code Input View or Map View.

Any key press dismisses the **Input Icon Guide**. Holding the **Wolo Code Proceed Button** (Go) on the decode page or the **Search Map Button** in the **Unrecognized Code Dialog** prevents the guide from opening automatically again in that browser. Select **show guide** in **Info Modal View** to reopen it.

The **Info Code Reference Note** in **Info Full View** appears below the City and Region format panels and stays visible across both tabs.

**Supported Languages** in **Info Full View** sits below the usage steps. **Supported Language Tags** use subtle, rounded labels in light and dark mode. The English tag stays in place when switching between the **City** and **Region** tabs. In light mode, both labels have extra padding and use accent text, as does the pipe. The selected label is bold and the other label uses a lighter weight.

## Unexpected Error Dialog

**Crash Reload Countdown** starts at five seconds when the first crash prompt in a tab becomes visible. The app clears its cache and reloads once. If the crash returns, the dialog shows **Clear cache & reload** and the support contact. Manual reload or opening the stack trace stops the countdown.

## Map View: camera navigation

Wolo map links accept `?zoom=17` and keep the requested zoom within the map’s supported range. Without a valid zoom, links open two levels below the active map source’s maximum. The dialog shown when opening a link has its Close button at the top right.

The Terrain Map Canvas and alternate map sources keep manual pan and zoom in control: wheel, touch, drag, double-click, and camera-key input cancel automatic location focus, including its delayed final fit and chrome pan. New location selections, map-source changes, and entering Wolo Code Input View discard earlier camera callbacks. Bounds focus uses the full projected bounds and actual map dimensions with consistent padding, including across the dateline, so it does not zoom in too far before fitting back out. Focusing the current center works without a pan event, and camera limits stop animation cleanly.

Map View filters small direction reversals within trackpad pinches reported as Ctrl+wheel while allowing a sustained reversal or a new pinch to change direction.

## Map View: Pin Adjustment D-pad

Hold an existing marker for half a second. Keep holding and drag to place the draft crosshair while the map stays still. Release to resume map gestures. A movable crosshair starts at the marker's exact location and the marker and info cards are temporarily hidden. Drag the crosshair or use the directional buttons or arrow keys to nudge it one screen pixel at a time. The **Pin Adjustment D-pad** has a rounded center and two side arms. Up and down stack in the center, and left and right sit on either side. The arrow glyph glows on press, and the panel uses the same frosted background as the other map controls. The **Camera D-pad** remains available for camera movement, and the **Locate Button** stays centered below the **Pin Adjustment D-pad**. Hold a directional button to keep nudging. Panning and zooming keep the crosshair anchored to the draft location. The checkmark on the right applies the move and refreshes the location details. The × on the left or Escape discards the draft. Opening and applying the adjustment keep the current map framing.

## Map View: OpenStreetMap coverage

OpenStreetMap caps manual and automatic zoom at level 19. Switching from a deeper zoom to OpenStreetMap sets the camera to level 19 without a notification. When tiles fail at a supported zoom level, the map steps out until tiles load or the minimum zoom is reached. The **Map data not yet available** notification accompanies missing-tile fallback. Tile failures during a fallback transition remain eligible for the next zoom-out step. Events from older zoom levels do not affect the current view.

## Country and regional choices in city selectors

Nearby and matching-city lists show each shared geographic path once, with dotted branches to the city buttons. A standalone result shows its full path, and each grouped button has its full path as its accessible name. Each **City Result Button** gives the final city name a distinct bold weight and keeps the preceding parts of the backslash-separated path regular. **Google Maps City Results** have a lightly tinted group with **Google Maps Attribution** at the bottom.

City rows in **Input Previous City Popup** show their city name in bold. The **Full City Path Tooltip** shows the full backslash-separated path on hover for a **City Result Button** or a city row in **Input Previous City Popup** when the visible label omits some of the path.

Map View place search uses a city as the code reference when a registered city grid covers the selected position. The country or regional reference is the fallback.

The nearby, matching-name, and previous-city dialogs share the **Cities** and **Regions** tabs in `CityRegionOptions.php`. The tabs use the centered pipe, fading underline, and keyboard controls of **Info Full View**. **Search cities** looks up registered cities and **Search regions or countries** filters the region registry by name and alias. The current reference is highlighted when available, and previous cities and regional references appear in their respective tabs. Both search fields use underline-only styling. Switching tabs keeps the picker’s top, width, and shared controls fixed as its height adapts.

The previous-city and nearby versions of **Choose city or region** open with the **City** and **Region** tabs at the top. The **Anchor Icon** and **Close Button** have matching visible insets from the top and their respective side edges. Selecting a region that covers the map pin uses the pin's calculated index. Selecting another region pre-fills its name in the **Wolo Code Input** and positions the cursor for index entry. Calculated and previous regional references retain the outlined monospace index badge.

The **City** and **Region** tabs, search fields, and result lists stay centered in **Choose city or region** whether the list scrolls or fits. In light mode, both labels have extra padding and use accent text, as does the pipe. The selected label is bold and the other label uses a lighter weight. In dark mode, the selected tab uses accent text over a transparent header. The fading underline marks selection in both themes. Keyboard focus adds an inset outline.

Hover over or keyboard-focus the **Code Reference Info Icon** at the bottom right of **Choose city or region** to reveal the **Code Reference Hint**. The icon has equal bottom and side insets. The hint opens beside the trigger with a pointer, a centered **Code Reference Hint Icon**, and a divider between two paragraphs that share the same typography and omit closing full stops. In the second paragraph, “Their use” starts a new line.


The Address Panel omits the Code reference selector and Propose a city button.

The full Info view has City and Region tabs for the two plain-text formats. The equal-width tabs keep a visible pipe centered above the fading rule, whose gradient peak moves beneath the selected label. Both examples use inline “e.g.”, and the Region tab places “Mt. Everest” below its example, aligned with the right end of the fading rule. Both panels share the same layout so the usage steps stay in place when switching tabs.

## Regional reference and city proposal controls

| Section | Controls | Behavior |
| --- | --- | --- |
| City Proposal Modal View | `#no_city_message`, `#no_city_name`, `#no_city_country`, `#no_city_include_location` | Name is required; country and selected location are optional. |
| City proposal confirmation | `#no_city_request_id`, `#no_city_email_details` | Displays an acknowledged request ID, opens an editable email draft, and retains a fallback email link. Closing does not cancel an already submitted request. |


The Bottom Notification Bar (`#notification_bottom`) sits above modal dialogs and the Overlay Layer.

## Map info window

The map info window scrolls when its content exceeds the available width or height, keeping the Wolo Code and location actions accessible on macOS Safari and in small map views.
Long-pressing the external maps button in the Map View info window copies the Wolo Code jump link as plain text, including its trailing slash. Standard and satellite Wolo Code links open **Address Preview** over **Map View**. A trailing period in the path opens **Map View** directly at the **Location Wolo Marker** and **Location Wolo Label View**. **Address Preview** keeps the three grid words on one line and reduces their size only when they exceed the available width. The Close button is centered 20 px below the modal. The decoded address is vertically centered within the four-line area between the down arrow and Go, and longer addresses scroll within that area. The trailing-slash variant is called **External Map Redirect**. It uses the same modal with a Stop button and the page-wide loader visible above the overlay. The External map control in profile settings chooses where these links and other external map actions open.

On narrow screens, Address Preview and External Map Redirect keep the Wolo logo at the top and the page footer at the bottom. The Code wordmark sits near the base of the Wolo wordmark, as in the Info modal. In light mode, the Close button has a tinted fill, visible outline, and dark teal icon against the white background.

## Bookmarks modal

Saved tiles show the title, optional segment, and compact Go button in the bottom-right corner with padding while collapsed. When expanded, Go moves to the bottom-right of the full tile with space below the details. Go opens the saved location; tapping the rest of the tile expands the Wolo Code and street address. The three-dot menu provides icon-labeled Edit, Sync to cloud for local bookmarks, and Delete. Its size and right inset match Go. The title bar stays full-width in both collapsed and expanded states. Titles and indented subtitles stay anchored on the left; clicking their header does not select text or display a caret. The expanded Wolo Code block is left-aligned as a group at the same indent as the segment. Within it, the first letter of the city and the first letter of the first code word share exactly the same x-position, matching the info display layout. The leading slash occupies its own grid column; the city and code words share the second column so their starting positions cannot drift. Street address lines stay centered, with a blank line between address line 1 and 2 when both are nonempty. Single-line addresses get no extra gap.

The add/edit form contains Title, Segment, and one optional Address field with a split/merge icon. Splitting reveals optional Address line 1 (e.g. 12 MG Road) and Address line 2 (e.g. Flat 4B, second floor). Merging displays both lines joined with a comma and remembers their split until the merged text is edited. Saving while merged stores all displayed text as line 1 and clears line 2; saving while split stores both fields separately. Either or both lines may be blank. Existing two-line bookmarks open split; legacy address text is treated entirely as line 1. Saved lines display together in the expanded tile, map Address Panel, and QR/export flows.

Local bookmarks have an info icon in the top-left corner. Clicking it shows storage and sync guidance in the bottom notification pill. Sync to cloud is in the three-dot menu. Sync is dimmed while signed out and opens sign-in when clicked; while signed in, it saves the bookmark to the cloud before removing the local copy.

Guide captions: the decode scanner and its parent stay above the guide overlay. In **Wolo Code Input View**, the **Input Icon Guide** displays “Input mode” below the **Input Mode Button**. Scan and Saved captions appear above their decode buttons; the map Saved caption appears below its bookmark button. Previous stays enabled during the guide even when city history is empty; its normal availability returns after dismissal. Static copyright footer text hides the browser caret without affecting input cursors. In map views, the copyright year link is white with a dark shadow for contrast over map tiles.

The Input Icon Guide keeps the Input City Hint, Input City Source Controls, Input Box and Wolo Code Proceed Button in their live positions in Wolo Code Input View. The Account Button and Camera D-pad also keep their positions when the guide opens or fades out. The **Map Search Cluster** (`#map_search_cluster`) uses one responsive position in the live map and Input Icon Guide, including the top safe-area inset. The Place Search Input, Map Previous City Button, Map Scan Button and Map Proceed Button keep their positions as the guide fades out.

In **Wolo Code Input View**, the **Guide City Example** (`#decode_guide_city_example`) displays Bengaluru with an “Example city” caption in the **Input City Hint** while the **Input Icon Guide** is open. Dismissing the guide restores the live city and **Input City Status**.

The **Map Scan Button** (`#map_code_scan_button`) opens **Wolo Code Scan Dialog** from the right edge of **Place Search Input**.

The Map View scanner and search artwork use the primary accent (#69B7CF). Both Map View and Wolo Code Input View use `Scan.svg`, a scanner icon with four corner markers and a centered filled rounded rectangle.

The profile artwork (default icon and signed-in avatar) is 42px with a padded tap target. Narrow Map View centers the bookmark and profile horizontally in the spaces beside the logo and vertically in the header. The logo fits between the reserved control spaces.

The label and Info modal logo groups share a 12px right offset with the centered main-page logo. In Map View and Wolo Code Input View, the Code wordmark matches the size in the Info modal. Code sits beside Wolo on narrow screens and below it on desktop. The desktop main-page logo keeps a 10px gap from the right screen edge.

Tap the **Wolo logo** to open wolo.codes. Press and hold it for half a second to clear the app cache and reload. The Wolo logo suppresses the iOS Safari link preview for this gesture.

## Label modal

The label prefills Title with the selected Google place name, Segment with its unit or suite when provided, and Address with the formatted place address or the resolved street address. Existing label edits and saved details take precedence.
The bookmark button, centered Label heading, and Close button share one row above the label. On narrow screens in light mode, both buttons have a tinted fill, visible outline, and dark teal icons against the white background.

The three Wolo Code words use dark teal (#1F4E5F) in edit mode and 80% black (#333333) in preview mode. The top border, corner frame, and “scan or enter at www.wolo.codes” footer use the primary accent (#69B7CF) in both modes.

The **Download** button saves a PNG with the complete Wolo Code logo at its preview size.

The Label modal also provides the optional Address split/merge control with line 1 and line 2 examples. Existing two-line addresses open split; toggling preserves boundaries until merged text is edited. Saving while merged stores the displayed text as line 1 and clears line 2. Preview, print, and image exports show only the address text, preserving split lines and excluding the editing controls and placeholder examples. Closing and reopening the label restores its address fields.

In both Saved and Label modals, the address split/merge icon appears only while the address editor or its toggle has keyboard focus. The icon sits at the bottom-right of the address line 1 field. Its gray lines stay the same in both states; only the filled primary-accent (#69B7CF) triangle changes direction, pointing down to split and up to merge.

Wide Map View uses a 42px by 42px bookmark container joined without a gap to the left edge of the search input. Controls in Map View (Place Search Input, Bookmarks, Account, Info, Wolo Code, Locate, Switch map, and Camera D-pad) replicate the transparent background effect of the Go button (#decode_button, using rgb(255 255 255 / 50%) in light mode and rgb(34 34 68 / 50%) in dark mode with frosted glass blur).

Saved-address navigation and the info-window Address action use the same Address Panel renderer. Both preserve the separator between saved address lines and show the address QR button whenever the address has nonempty text. The QR payload retains both lines in order.

Hold the Scan Button for 500 ms to open the Scan Debug Log and enter Region Inspection. The Scan Frame uses bright moving dashes in live debug mode and a bright solid border on the frozen image or with reduced motion.

Scanner card and optional details: the Wolo Code Scan Dialog first looks for straight or rounded card boundaries across the available image. When a portrait Card Region covers the current focus, the scanner searches inside it for the smaller landscape Wolo Code Region before searching for markers elsewhere. OCR starts inside the code box. When a close-up clips the outer card, the scanner searches the full camera viewport and reads the inner Wolo Code Region on its own if its frame is visible. Live confirmation searches a padded crop around the previous card when it fits within half the frame. If the code box or card has moved outside that crop, the scanner searches the full frame again. Still-image OCR tries the inner code box with block and sparse-text modes before trying the card crop. Optional detail reads stay inside the detected card. The dashed Scan Frame guides alignment across the full visible camera image. Review zoom and pan define the visible photo crop for detection and OCR. The Address icon expands optional Title and Segment fields above the city/words section and Address line 1 and Address line 2 below it, matching the card. The existing Go arrow opens the reviewed address; there is no duplicate caret action. Cancel is a circular Close icon button with an accessible label. The modal grows with its content up to the viewport height with a gap above and below to reveal its extent before its body scrolls. A bookmark Save action saves the reviewed city, words and optional details directly while keeping the scanner open; Title is required for saving, and signed-out saves stay on the device. Title and Segment are separate rows above the inner box; both address parts are below it inside the card, line 1 first with blank-paragraph spacing before line 2. Wrapped rows stay in their paragraph. Edited values survive recognition of the same card and flow into the decoded location and its label/save editors on Use address. If Address details are expanded when Use address is chosen, the Address Panel opens immediately on decode with the recognized or edited address and stays open after reverse geocoding; collapsed details retain the normal closed panel behavior. The core code remains usable when the card or optional text is unreadable. Region Inspection can show the portrait Card Region in purple as soon as its boundary is detected, even before the blue Wolo Code Region is found. The full preview stays visible for reframing.

## Map and location lifecycle

Location Wolo Label View remains open across background service-worker updates. New page assets apply on the next navigation or manual refresh. Completed/superseded Location Accuracy Indicator sessions ignore queued geolocation callbacks. When a fix is accepted automatically or by pressing the Location Proceed Button, a very faint, non-interactive FF silhouette at 18% opacity stays visible with the resulting Wolo Code. Entering Wolo Code Input View or another map source hides the Apple Maps stage, including when MapKit finishes loading later. Hidden Google POIs do not replace coordinate-selected results on non-Google maps.


## Multiple map places and route sharing

Shift+Go retains the current info card while opening another. Info cards have no close button. Backspace or Delete removes the active card and its marker, or the focused Places row; typing in a nonempty search field or another editable field keeps normal editing behavior. Click a retained card to make it active before removing it.

The primary-accent Places icon uses two list items, shows a **Places** hover tooltip and opens the ordered list when at least two places exist. The rounded panel matches the controls’ glass treatment (50% white in light mode, 50% dark blue in dark mode, with 4px backdrop blur). Place names begin with a capital letter and have a faint text halo for contrast over the glass. Soft rows use letter badges matching the map markers: A–Z, then AA–AZ, BA, and onward. Map-marker letters have a faint white glow for legibility. Each row places the remove control to the left of the drag handle at the far right. The drag handle uses an equals sign; both it and the remove control have faint backgrounds and appear on row hover or keyboard focus (always visible on touch devices). A horizontal line between rows marks the drop boundary, with the upper/lower half of a hovered row selecting before/after. The drag handle supports mouse/touch reordering; focus the handle and use Arrow Up/Down for keyboard reordering. A hover or keyboard-focus **×** removes that place and its marker; touch devices show the remove control continuously. Removing or reordering places refreshes the letter labels and route order. When multiple places exist, the Address box shows the active marker’s letter in a circle at the top-left, with slight padding around the top caption line; the badge disappears for a single place. Info cards omit the letter badge.

The bottom icon toolbar uses the existing external-link icon for **Directions** and the existing share icon for **Route**. Tap/click Route to share a Wolo Code based URL. Hold it for 500 ms to share a coordinate based URL. Sharing uses the native share sheet where available and copies the link otherwise. Both URL types use `/?from=...&via=...&to=...` with repeated `via` parameters for additional stops. Wolo routes preserve each opened card's full city/region reference and three words; unopened search results use a globally resolvable regional Wolo Code. Coordinate routes preserve latitude/longitude directly. Both formats restore all ordered markers and fit them in view; Wolo decoding waits for the word list and resolves the complete route before adding markers. Invalid or unknown stops show an error. Select a marker or row to open its info card. Directions follow the list order and split long routes into overlapping batches for mobile Maps support.

City-list, Go, Places, external-link/Directions, route-share, and address icons share a subtle 8% grow on hover and keyboard focus. The artwork scales over 240 ms while hit targets and captions stay stationary; reduced-motion preference removes the transition.

## Wolo Code Scan Dialog

Tap the **Scan Button** in Map View or Wolo Code Input View to open the scanner. Hold it for 500 ms to start in debug mode. The **Scan Debug Log** overlays the viewfinder and shows elapsed times for camera startup, detection, OCR and each processed frame. It pauses in Label Edit View, resumes on Rescan, and clears when the dialog closes.

In Label Edit View, Rescan sits at the top left, aligned with Close, after capture or Typing. The Bottom Controls Panel keeps Save on the left, Address Details in the center, and Go on the right while the fields scroll. Save and Go sit 24 px in from the dialog edges. The Scanner Status Message uses theme-aware frosted glass over the frozen Viewfinder. Go follows the active theme in both paths. The Viewfinder uses a solid theme color during live scanning and a theme-aware chequered background behind the frozen preview. Live video fills it while preserving the camera's aspect ratio. Flashlight appears between Gallery and Typing when the active camera supports continuous light and switches off when the camera is released. Zoom Controls sit in a horizontal row below the Viewfinder. Reset Zoom sits between Zoom Out and Zoom In. It shows a magnifying glass at 100% and the current percentage at higher zoom levels. Press it to return to 100%. Each control shows a circle on hover, press or keyboard focus.

When a read fails, the Wolo Code Scan Dialog looks for four border edges around the Card Region or Wolo Code Region and tries perspective correction before retrying with a whole-frame rotation. The Scan Debug Log identifies the border used for correction.

In **Label Edit View**, empty Title, Segment, Address line 1, and Address line 2 fields shimmer while their OCR pass runs. Recognized text fills in when the read finishes, and edits made during the read are preserved.

OCR skips the label logo, footer and blank rows. The first readable address paragraph fills Address line 1.

In the Wolo Code Scan Dialog, the OCR worker can preload during page idle and is reused when the dialog opens. Gallery starts OCR setup before file selection and decodes the selected image while the worker gets ready. Three exact, high-confidence words can open Label Edit View when the city is unreadable. Live confirmation rechecks the previous card crop when available and reads the smaller code box inside it. City uses the same underline as the three word fields. Hiding the page releases the camera. When the page is visible again, a live scan resumes with a fresh camera stream. Rescan returns from Label Edit View to an edge-to-edge live Viewfinder.

The Top Bar Loader stays visible through the Input Icon Guide’s full closing fade.

The Wolo Code Scan Dialog reads landscape labels from native camera pixels and can straighten a slightly tilted label. Label Edit View opens after one high-confidence read or two matching three-word reads in the same region, with one missed frame allowed. Gallery reads the detected code box first and can retry with sparse-text OCR. Label Edit View shows the city and words while optional details finish reading. A successful capture shows the message "Please verify the code below". Review the fields and choose Go to open the address.

## Site Header

The **Header Slogan** reads **digital words address** and links to the app. The app's **Info Headline** uses the same slogan and links to **About**.

## Labels

The **Labels** gallery and **label maker** display the city directly above the first word with matching left edges. The opening backslash sits to the left of the city. Both the full label and code-only variants use this alignment in previews and downloads.

In **Labels**, each **Label Card** starts with the place title and its **Label Permalink**. **Label Previews** sit beside **Label Details** and **Label Links** on desktop and stack above them on mobile. **Label Links** offers **Open location**, **Open dynamic label**, and **Open code-only variant** where available. **Dynamic URLs** expands to show the full **Dynamic label URL** and **Dynamic code variant URL** as wrapping links. **Label Card** surfaces follow the theme and **Label Previews** are centered on white. **Copy Label Details** copies the title, details, and links. It appears on hover or keyboard focus and stays visible on touch. **Collapse All / Expand All** toggles the gallery between title-only rows and full cards. Each **Label Disclosure** uses a dotted rule and a plus or minus to toggle its card.

## About

The **About Title Illustration** is a theme-aware lockup under **Get Wolo Code** displaying the Wolo Code logo and **digital words address** beneath it.

The **About Headline** on `/about` reads “Share any spot in your city with three everyday words”. The **Lalbagh Hero** shows four gates in an illustrated aerial view of Lalbagh Botanical Garden. The east and west gates angle inward, clear of the road. The **Lalbagh Hero Marker** alternates between the path beside the Glass House and West Gate. The **Lalbagh Hero Marker** breathes gently with its tip fixed on the path. The **Lalbagh Hero Code** shares the dark teal background of the **Pillar Plaque**. Bengaluru and the first word share a left edge as the words appear in sequence. The **Lalbagh Hero Marker** has a thin white outline. With a mouse, the pause button fades out after two seconds, returns on hero hover and reaches full opacity nearby or on keyboard focus. The **Lalbagh Hero Pause Control** in the lower right pauses and resumes the sequence. With reduced motion, only the complete Glass House example appears and the control is hidden. The caption asks “Meet me at Lalbagh” — but where exactly? The **Lalbagh Hero Caption** highlights “where exactly” in the primary accent and rises into view once. The **Address Comparison** draws its arrow toward the code, then lifts the code panel into place. Reduced motion skips both entrances. It explains how to share a precise spot.

The **Address Comparison** shows the street address near Lalbagh Glass House on the left and the text code `\ Bengaluru leopard lotus guitar /` on the right. The **Street address** and **Wolo Code** headings share a row above the two columns. **Wolo Code** sits outside the rounded panel. Bengaluru sits above the words in the same two-line format as **Real Wolo Code examples**. The arrow points down on narrow screens, where the address appears above the code. Both versions appear together without waiting for an animation.

**“Meet me at pillar #11”** uses the heading’s own quotation marks with a small gap after the opening mark. When the heading wraps, “pillar #11” aligns with “Meet me at”. The heading is followed immediately by the **Airport Drop-off** illustration. The paragraph below asks what would happen if every spot had a number. On the right, the first visible line about invisible pillars starts level with the top of **Airport Drop-off**, above the **Virtual Pillar Explorer**. The **Sharing Caption** asks visitors to share their city and three words so their guest sees a pin on the path. It is centered across both columns below the airport example and the **Virtual Pillar Explorer**. On narrow screens this group follows the airport example.

The **Virtual Pillar Explorer** shows three imaginary pillars about two metres apart in an illustration of Lalbagh Glass House in Bengaluru. The **Pillar Buttons** select the left, middle or right spot with a pointer or keyboard. The two side pillars sit slightly farther back. Each translucent pillar overlaps its shaded ring, and the **2 m Scale** uses terracotta lettering and lines. The middle pillar starts selected with its complete **Pillar Plaque** visible. Activating any pillar, including the current one, reveals its number digit by digit from the left, then the three words one at a time. Selecting again restarts the sequence. Reduced motion shows the complete result immediately. Moving one step changes the last word among `guide`, `guitar` and `hair` for these three particular points. The **Live Example Card** updates the **Lalbagh Sample Code** (initially `\ Bengaluru leopard lotus guitar /`), **Copy Sample Code Button** and **Open this spot on the map** immediately, even while the plaque animates. The **Format Breakdown** explains why you share the city with the three words. The map link opens the selected **Location Wolo Marker** in **Map View**.

**Where should we meet?** pairs the **Wolo Code demo** and three steps, **Pick any spot**, **Share the code, link or label** and **Open and walk right there**. **Share the code, link or label** offers a spoken code, a map link or a Wolo Code label with the full address. **Open and walk right there** explains that guests can scan a Wolo Code label in the app, enter the code by typing or speaking, or open the link before tapping **Navigate**. All three steps appear together above the **Demo Frame**. At 861px and above they form one row above the wide video. Narrower screens stack them above the tall video. The **Demo Thumbnail** matches the selected format. Resizing across the breakpoint preserves playback position and whether the video is playing or paused.

The 60-second **Wolo Code demo** opens with the **Wolo Code Logo Reveal** and cuts to the **Creator Introduction** at 0:03.2. The portrait shot starts wide and eases into a gentle zoom and pan, keeping the illuminated Wolo Code sign visible throughout. The portrait frame fades to warm off-white below the presenter. The **Creator Nameplate** reads “Ujjwal Singh” above “Inventor” in both editions. In wide shots the nameplate fades in above the illuminated sign. Both nameplates fade out from 0:06.07 to 0:07.03 while Ujjwal continues speaking. The portrait **Lalbagh Hero** shows the **Wolo Code Logo** directly on the dark background. The **Lalbagh Hero Marker** keeps a single sharp circular center throughout the zoom. A translucent **Logo Backplate** with softly blurred edges separates the logo from the light backgrounds in the airport, pillar and call scenes and on the **Demo End Card**. The **Demo Soundtrack** lifts “Code” by 4 dB in the spoken introduction in both editions. Both editions use a soft blue glow around the lettering, with a slightly wider halo in portrait. Ujjwal introduces himself on camera. At 0:09.37 the **Lalbagh Hero** fills the screen before he says “Meet me at the park” in voiceover. All four gates and the surrounding roads appear together before the camera zooms to the Glass House pin. The later scenes use warm off-white highlights and fine, stationary paper grain. The marker breathes gently around its fixed tip. The **Demo Thumbnail** and **Demo Captions Strip** show the question “Meet me at the park” followed by “One address. Hundreds of meeting spots” and “Where exactly?” The **Garden Location Caption** glows softly in both editions and lines up with the **Wolo Code Logo** in the wide edition. The narrator says “Wolo Code” in the number explanation. At 0:38 the narration and **Demo Captions Strip** say “Open the app and type the three words”. **Word Enlargement** briefly enlarges leopard, lotus and guitar in turn as the guest says each word. A faint teal glow follows the enlarged word. The other words and the closing slash stay fixed. The host asks “Tell me your Wolo Code?” In the wide **Airport Drop-off** scene, “one-one” appears in dark ink and “or ‘eleven’” in teal. The **Demo Soundtrack** uses the earlier piano and walkthrough music in both editions. Gero reads each complete sentence at 0:28 and 0:39 in a single take. Both editions use the original 3D **Wolo Code Logo Reveal**. The **Airport Transition** keeps its narration and external captions without repeating the line over the artwork. The wide **Wolo Code Logo** stays at the same height throughout the walkthrough. The piano continues beneath the isolated garden narration. The pillar scene reads “each covering a 1 m radius”. During **Tap Navigate**, the local map hides the wider street grid beneath it. The **Navigation Distance Counter** reserves three digit positions, keeping the metre unit and walking time fixed as the distance decreases. The **Call Transition** fades through white from the Glass House example into “Meeting someone?” at 0:34. The **Demo End Card** pairs “Three words. Your exact spot.” with **www.wolo.codes**, **Get it on Google Play** and a grey **App Store** badge marked “iOS coming soon”. Sparkles trace the edges of the link and badges. The film shows **Airport Drop-off** with pillar 11 at 0:17. The airport text reads “one-one” followed by “or ‘eleven’”. The smaller outer serials sit clear of the center ring and fade as the words appear. The **Airport Transition** dissolves from the **Lalbagh Hero** to **Airport Drop-off** as Gero says “At the airport, a pillar number tells you exactly where”. Gero continues as the scene moves from the numbered pillar to virtual pillars at Lalbagh Glass House and a three-word code. The **Demo Thumbnail** and **Demo Captions Strip** follow the revised illustration and timing. When Bengaluru appears above the left edge of the first word, a floating pin replaces the middle pillar. At 0:32 the **Glass House Marker** falls along a shortening dotted line, lands on the spot and settles. The endpoint has no shadow. The call shows the full code in the reply. In **Tap Navigate**, pressing **Navigate** reveals the **Navigation Globe** centered on Bengaluru, then zooms through the street grid over 2.3 seconds, slowing as it approaches the **Destination Marker** at Lalbagh Glass House. Blue water and green and sandy land give way to a single map. Progressively finer streets appear across the full phone screen as the garden comes into view. Flowers line the lawn behind the walkers at 0:52.

The **Demo Frame** uses the **Demo Thumbnail** as its poster. The **Demo Captions Strip** displays external English WebVTT captions from `/about/wolo-core.vtt` over the lower edge of the video. Cues omit trailing full stops. With JavaScript, the **Demo Controls Bar** replaces native controls with the **Play/Pause Button**, **Seek Bar**, **Time Readout**, **Captions Button** and **Sound Button**. The **Video Play Overlay** appears when paused or after a failed start. If starting or buffering makes no progress for eight seconds, the player pauses. The **Play/Pause Button** and **Video Play Overlay** can then reload the video at the saved position. Replay starts at the beginning. Muted autoplay starts once half the video is visible, subject to browser settings and reduced-motion preferences.

**Key Highlights** presents three tiles below **Ways to use Wolo Code**, stacking on small screens. **Meter-level accuracy** covers nearby locations and GPS accuracy. **Works offline** explains when saved city data is available. **Easy to share by phone** explains how familiar words help avoid mishearing and repetition.

**Real Wolo Code examples** lists three verified city and regional codes in separate rows (**Giga Texas — Door**, **Boudhanath Stupa — SE 2nd Level corner**, and **Everest Base Camp** using `Nepal 35`), each with an aligned code lockup, **Copy Example Button**, and **Open on map** link. **Open on map** is centered in a 64 px column between the place and code on wide screens. Each action shows a circle only when hovered. The **Copy Example Button** has a 16 px icon and appears when its **Wolo Code Cell** is hovered or the button receives keyboard focus. It stays visible on touchscreens. Narrow layouts pair each action with its text on separate lines. **Wolo Code Labels** and **App** occupy a separate pair of tinted tiles below the example list. They sit side by side on wide screens and stack on narrow screens. Matching **Showcase Media Frames** show the four-corner Lalbagh Glass House label on its own and a simplified app map with a route to the same spot, followed by descriptions with links to **Labels** (`/labels`), the label maker (`/label`), the web app (`/`), and **Features** (`/features`). The white label preview matches the App screen’s width, height, rounded corners and outline in both themes. The **App** preview follows the site theme. The **App** map shows a **Profile Picture Placeholder** with a thin rim at the top left and the **Wolo Code Logo** at the top right. The centered **App Label Card** stays white with dark text in both themes and has no corner marks. The city and first word share a left edge, with the opening backslash to their left. The **App Sample Address** sits at the bottom left, opposite the **App Navigation Arrow** centered with extra space inside its circle. The **Illustrated Overview Callout** links via **View the illustrated version** to **Slide**. **How the grid adds up** shows how the three dictionary indices give the middle pillar its illustrative number and displays the three grid metrics (1,073,741,824 combinations per reference, ~2 m spacing, and 1,024 words in the **public wordlist**) along with links to **FAQ**, **GIS integration guide**, and **Technical Paper**.

**Ways to use Wolo Code** shows the three app options after the walkthrough, and **Get Wolo Code** repeats them lower on **About**. **Open web app** leads as the primary action opening `/` with a **Wireframe Globe** and **No install or sign-in required** underneath. On wide screens all three options sit in one row; on narrow screens **Open web app** spans the top row above **Get it on Google Play** (**Android (PWA)**) and the gray **App Store** badge (**Coming soon · use web app on iOS**).

About links use colour and weight without underlining. An outward arrow marks the **public wordlist**. The **Address Note** immediately below **Real Wolo Code examples** uses the full content width for two centered lines on wide screens and wraps on smaller screens. It explains that Wolo Code complements a complete address and links to **Labels** for examples that include both. **Data use** closes **About** with paler grey disclaimer text and subdued links in both themes just above **Page Navigation**, explaining optional sign-in and linking to the **Wolo Code Privacy Policy** and **Wolo Code Terms of Use**. **Page Navigation** uses the original **About Title Illustration** on the tile that links to **Slide**.

## Slide

**Slide** (`/slide`) retains the illustrated **About** layout with the full-width **About Title Illustration**, **Intro**, the illustrated sections, **Data use**, **Appendix**, and **Get Wolo Code**. The **Wolo Code demo** appears on **About** only. **Page Navigation** links back to **About** and forward to **FAQ**.

## GIS Integration Guide (marketing page)

The `/gis_integration` page is linked from the site menu as **GIS integration**. **Schedule a meeting** opens the Google Calendar appointment page. **Download the PDF** saves `/gis-integration-guide.pdf` as `wolo-gis-and-location-platform-integration-guide.pdf`, which also links to the appointment page. **Discuss your integration** lists the details to share by email. The appointment scheduler also has a short URL at `/meet`.

## Site Footer

**Updated** is right-aligned in the shared footer across marketing pages. **Open web app** sizes to its globe and full label, including when the app options stack on narrow screens.

## App Launch

The **Launch Headline** reads **digital words address**. The **Launch Illustration** and **Wolo Code Examples** appear in the hero on `/press_release/launch`. On narrow screens the illustration sits above the introduction and the **Get the app** link. Every example uses three equally wide word tiles with a faint background.

## Technical Paper

The **Equations** and **Diagrams** on `/paper` follow the LaTeX paper. **Relative position** distinguishes capital theta from lowercase theta and uses an upright delta. Equations can scroll horizontally when needed. In dark mode, diagrams use light labels and strokes on dark cards. In-text citations jump to **References** and highlight the matching entry. **Download PDF** opens the IEEE layout with **A. Process** and its diagram at the start of page two.

The **Technical Paper** metadata row displays **IEEE Conference Paper Format | doc v1.3.0 | Download PDF** on one line, with **| doc v1.3.0 |** anchored exactly at the horizontal center using equal-width side columns. The paper footer places the version on the right; **Updated** remains at the bottom in the **Site Footer**. The paper includes Precision Wolo Code, its worked example, and a reference to the pinned WCode wordlist.

The **Technical Paper** **Download PDF** link places its download icon after the text.

The **Technical Paper** **Diagrams** and **Download PDF** show the full-height double-headed dimension arrow for Θ and D in Grid G.

The **GIS Integration Guide (marketing page)** explains grid rounding: about 1 m per axis and about 1.4 m maximum horizontal displacement for a roughly 2 m grid, in addition to source measurement error.

The **GIS Integration Guide (marketing page)** See also links use **Wolo Code** for the technical paper and word list.

The **GIS Integration Guide (marketing page)** describes coordinate precision in decimal degrees and arcseconds, latitude-dependent longitude spacing, and the distinction between coordinate precision and positional accuracy.
