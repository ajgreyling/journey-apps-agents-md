---
description: JourneyApps / Oxide project rules - Platform fundamentals, UI components, ORM usage, and coding patterns
globs:
  - "mobile/**/*.js"
  - "mobile/**/*.xml"
  - "cloudcode/**/*.js"
  - "schema.xml"
  - "sync_rules.xml"
---

# JourneyApps / Oxide Project Rules

JourneyApps / Oxide project (no TypeScript). This rule file defines platform fundamentals, UI components, ORM usage, and coding patterns for AI agents working in this codebase.

## Fundamentals

- App is built for the JourneyApps runtime and developed in Oxide. Helpers MUST NOT suggest using the Oxide IDE or JourneyApps Studio directly.
- The unified data model is defined in `schema.xml`. Each `<model>` becomes a DB entity (e.g. `<model name="mobileuser">` is accessed as `DB.mobileuser` in JavaScript).
- Mobile app views are defined in XML under `mobile/` (e.g. `*.view.xml`) with corresponding JavaScript controllers (`*.js`).
- Data sync and access control are configured via `sync_rules.xml` / data rules. Data is offline-first and syncs via JourneyApps PowerSync.
- CloudCode tasks live under `cloudcode/` for server-side logic and integration with external systems.

## Navigation

Reference: [View Navigation](https://docs.journeyapps.com/reference/get-started/journeyapps-fundamentals/view-navigation).

- All navigational actions are namespaced to `navigate.<action>()` (e.g. `navigate.link()`, `navigate.dismiss()`). Use `$:` in XML to evaluate in view context: `on-press="$:navigate.link('view_path')"`.
- **View path**: Unique path for a view (e.g. `'edit_user'`, `'tasks/task_1'`). Access current view path in JS via `view.path`. View stack: `journey.viewStack`.
- **View parameters**: Declare in view XML with `<param name="name" type="type" required="true|false"/>`. Pass when navigating: `navigate.link('view_path', param1, param2)`. List required params first; optional params last (omit trailing optional params when linking). Use `transform-value="$:functionName($event)"` to transform or load a param (e.g. from ID) before `init()`; the function receives `$event` with `value`, `param.name`, `param.type`, `param.required` and must return the value for the param.
- **link** (forward →): Adds a view to the stack. Use for linear workflows (A → B → C).
  - Syntax: `navigate.link(path, param1, param2, ...)`
  - Example (XML): `<button label="New User" on-press="$:navigate.link('new_user')" />`
  - Example (JS): `navigate.link('edit_user', currentUser);`
- **dismiss** (backward ←): Pops the current view and returns to the previous. Saves view state by default.
  - Syntax: `navigate.dismiss()` (to previous view) or `navigate.dismiss(path)` (dismiss until view at path is top). No params.
  - Without saving: `navigate.discard().dismiss()` or `navigate.discard().dismiss(path)`.
  - Example (XML): `<button on-press="$:navigate.dismiss('main')" label="Main Menu" />`
- **replace** (⇌): Replaces the current view (no stack growth). Use for top-level or non-linear flows. Target view’s `init()` runs (not `resume()`).
  - Syntax: `navigate.replace(path, param1, param2, ...)` or `navigate.discard().replace(path, ...)`.
  - Example: `navigate.replace('tasks/task_1');` or `navigate.replace('tasks/task_2', view.results);`
- **clear** (⇒): Clears the entire view stack and navigates to the target. Use e.g. for logout.
  - Syntax: `navigate.clear(path, param1, param2, ...)` or `navigate.discard().clear(path, ...)`.
  - Example (XML): `<list-item on-press="$:navigate.clear('login')" header="Log out" />`
- **resume**: Optional view function `resume(from)` called when the user returns to the view (dismiss or back). `from` has `path`, `dismissed` (true if dismiss was used), `back` (true if back button was used).
- **Back button**: Default behavior is like `discard()`. Override with `on-back` on the view: `on-back="$:navigate.dismiss()"` (save on back) or a custom handler; return `false` or trigger navigation to suppress default.

## UI Components

Reference: [All UI Components](https://docs.journeyapps.com/reference/build/ui-components/all-ui-components).

- All UI components are defined in view XML files and can be bound to controller variables and object fields.
- Common attributes across components: `show` / `hide` (boolean expressions), `label`, `required`, `disabled`, `style`, `class`.

### XML Fields (Attributes)

Common attributes shared across UI components: `align-content`, `align-controls`, `align-label`, `bind` (variable/field for data), `clear-button-visibility`, `control-order`, `disabled` (boolean), `error-message`, `hide-if`, `icon-position`, `id`, `label`, `label-case`, `label-color`, `modifier-text`, `on-change`, `on-press`, `placeholder`, `required` (boolean), `show-if`. Components may also use `style`, `class`, `theme` (see below), `font` (custom or system font; Runtime 4.88.0+). Layer components (dialog, actionSheet, notification) use `show` (boolean) to control visibility.

### Component Styling & Configuration (Runtime 4.83.0+) Define themes in `config.json` (app) or `main.view.config` (view-level overrides). Themes: color schemes (`light-colors`, `dark-colors`), sizing (`small`, `medium`, `large`). Default themes: `light` (light-colors + medium), `dark` (dark-colors + medium). Define in config: `{ "themes": [{ "name": "admin", "colors": { "system": { "primary": "crimson" }, "custom": { } }, "components": { } }] }`. Extend themes: `"extends": ["admin", "dark"]` (left-to-right). View config overrides app themes only; cannot define new themes. Per-component: `theme="admin"` attribute, or attribute-level (e.g. `font-size`, `icon-size`, `content-padding`, `color`). **journey.config**: `setTheme(name)`, `getThemes()`, `getTheme()`, `getComputedThemes()`, `getComputedTheme()`. Enable **Advanced theme support** in OXIDE for autocomplete and view-specific config.

### Change your App Font Default font is Fira Sans. **System fonts**: In `config.json`, set `"font_override": "Arial"` (or another system font) to override app-wide; font must be installed on device, else falls back to Fira Sans. **Custom fonts** (Runtime 4.88.0+): Upload `.ttf` files to Assets (fonts subfolder); in `config.json` add `"fonts": [{ "name": "NotoSansRegular", "path": "fonts/NotoSans-Regular.ttf" }]` and `"font_override": "NotoSansRegular"`. Only `.ttf` supported. **Per-component font** (Runtime 4.88.0+): Use `font="NotoSansRegular"` or `font="Arial"` on most components; fallback to Fira Sans if not found.

### Show / Hide Use `show-if` or `hide-if` with literal `true`/`false` or a variable/field that evaluates to true/false (JavaScript truthiness). Required validation is skipped when hidden. Change the variable in JS to dynamically toggle visibility. **Exceptions**: `sidebar` itself cannot be hidden (individual items may be); `capture-coordinates` when hidden still captures location in background. **Important**: `capture-coordinates` visibility cannot be dynamically toggled—it must be either visible or `show-if="false"` (background capture). **Truthiness**: integer/number/single-choice-integer → 0 and null = false; text → empty string and null = false; single-choice → null = false; objects/location → null = false; multiple-choice → null and empty = false; boolean → null and false = false.

### Input Components

- `text-input`: Enter text or number values
    - Properties: `field` (binds to object field), `value` (binds to variable), `label`, `placeholder`, `type` (`text`, `number`, `email`, `password`, `tel`, `url`), `required`, `disabled`, `readonly`, `max-length`, `min`, `max`, `step` (for numbers)
    - Events: `on-change`, `on-focus`, `on-blur`, `on-enter`
    - Example:
      ```xml
      <var name="job_name" type="text"/>
      <text-input label="Job name" bind="job_name" required="true" />
      ```
  - `date-input`: Select a date from a date picker
    - Properties: `field`, `value`, `label`, `required`, `disabled`, `min-date`, `max-date`, `format`
    - Events: `on-change`
    - Example:
      ```xml
      <var name="delivery_date" type="date"/>
      <date-input label="Delivery date" bind="delivery_date" required="false" />
      ```
  - `datetime-input`: Select a date and time
    - Properties: `field`, `value`, `label`, `required`, `disabled`, `min-date`, `max-date`, `format`
    - Events: `on-change`
  - `time-input`: Select a time
    - Properties: `field`, `value`, `label`, `required`, `disabled`, `format`
    - Events: `on-change`
  - `toggle`: Toggle a boolean value
    - Properties: `field`, `value`, `label`, `required`, `disabled`, `mode` (`toggle`, `radio`, `checkbox`), `status-true`, `status-false`
    - Events: `on-change`
    - Example:
      ```xml
      <var name="agree" type="boolean" />
      <toggle bind="agree" label="Toggle label"/>
      ```
  - `single-choice-dropdown`: Select an option from a list. Variable must be type `single-choice` or `single-choice-integer` with `<option key="...">Label</option>` children.
    - Properties: `field`, `value`, `label`, `options` (array of `{key, label}` objects), `required`, `disabled`, `empty-label`, `empty-message`, `dialog-title`, `search-controls` (`auto`, `none`, `show`)
    - Events: `on-change`
    - Example:
      ```xml
      <var name="selected_country" type="single-choice">
          <option key="us">USA</option>
          <option key="uk">UK</option>
          <option key="de">Germany</option>
          ...
      </var>
      <single-choice-dropdown label="Country of residence" bind="selected_country" required="false" />
      ```
  - `single-choice-radio`: Select an option using radio buttons (same var/option structure as single-choice-dropdown)
    - Properties: `field`, `value`, `label`, `options` (array of `{key, label}` objects), `required`, `disabled`
    - Events: `on-change`
    - Example: use a `single-choice` or `single-choice-integer` var with `<option key="...">Label</option>` children; bind with `bind="var_name"`.
  - `multiple-choice-checklist`: Select multiple values from a list (bind to variable of type `multiple-choice` with same `<option>` children)
    - Properties: `field`, `value` (array), `label`, `options` (array of `{key, label}` objects), `required`, `disabled`
    - Events: `on-change`
  - `object-dropdown`: Select an option from a query or array (single object or array of objects since 4.84.0)
    - Properties: `query` (binds to `query:model` or `array:model` variable), `bind` (selected object or `array:model`), `label`, `required`, `disabled`, `empty-label`, `display` (template for dropdown items), `placeholder`
    - Events: `on-change`
    - Example (single selection):
      ```xml
      <var name="countries" type="query:country" />
      <var name="selected_country" type="country" />
      <object-dropdown label="Country of residence" query="countries" bind="selected_country" required="false" />
      ```
    - Example (multiple selection, runtime 4.84.0+):
      ```xml
      <var name="countries" type="query:country" />
      <var name="selected_countries" type="array:country" />
      <object-dropdown label="Countries" query="countries" bind="selected_countries" required="false" />
      ```
    - JS: `view.countries = DB.country.all();` or `view.countries = DB.country.all().toArray();`
  - `scan-barcode`: Scan or enter a barcode manually
    - Properties: `field`, `value`, `label`, `required`, `disabled`, `types` (e.g. `QR_CODE,CODE_39,CODE_128,UPC_A,EAN_13`), `allow-manual-entry`
    - Events: `on-change`, `on-scan`
    - Example:
      ```xml
      <var name="product_barcode" type="text" />
      <scan-barcode bind="product_barcode" label="Scan the Product's Barcode" />
      ```

### Media Components

- `capture-photo` / `display-photo`: Capture or display photos/images
    - Properties: `field`, `value`, `label`, `required`, `disabled`, `max-width`, `max-height`, `quality` (capture-photo only)
    - Events: `on-change`, `on-capture` (capture-photo)
  - `capture-file` / `display-file`: Upload a file from desktop and/or display a file
    - Properties: `field`, `value`, `label`, `required`, `disabled`, `accept` (file types), `max-size`
    - Events: `on-change`, `on-upload` (capture-file)
  - `capture-signature` / `display-signature`: Digitally capture or display a signature
    - Properties: `field`, `value`, `label`, `required`, `disabled`, `width`, `height` (capture-signature)
    - Events: `on-change`, `on-capture` (capture-signature)
  - `capture-coordinates` / `display-coordinates`: Capture or display GPS location on a map with markers
    - **Standard Properties:**
      - `bind` (required): Binds to a variable of type `location`. The component uses GPS to set this value, which updates as accuracy increases. Must be a variable or field of type `location`.
      - `label`: Label text for the component
      - `required`: Whether location capture is required
      - `id`: Component identifier for JavaScript method access
    - **Advanced Properties:**
      - `height` (default: `500`): Height of the map component in pixels
      - `allow-zoom` (default: `false`): Display zoom controls and allow zoom gestures (touch/scroll)
      - `allow-dragging` (default: `false`): Allow panning the map through touch gestures or mouse click-and-drag
      - `align-controls` (default: `left`): Alignment of map controls (`left`, `center`, `right`). Only visible when `allow-zoom` or `allow-dragging` is enabled.
      - `show-markers` (default: `true`): Show or hide all markers on the map. Individual markers can also use `show-if`/`hide-if`.
      - `show-if` / `hide-if`: Conditional rendering. Use `show-if="false"` for **background GPS capturing** (captures location without showing the map UI).
    - **Events:**
      - `on-change`: Triggered when the location value changes (introduced in Runtime 4.82.0)
      - `on-location`: Triggered when user selects a location on the map (requires `allow-zoom` and `allow-dragging` to be `true`). Event parameter: `$value` (Location object with `latitude` and `longitude`).
    - **Child Components - Markers:**
      - `<marker>`: Display a single marker at a specific location
        - Properties: `bind` (location object), `label` (marker label), `latitude`, `longitude`, `icon` (icon name), `show-if`/`hide-if`
        - Example: `<marker label="You are here" bind="current_location" icon="fa-home" />`
      - `<marker-query>`: Display markers from a query result
        - Properties: `query` (binds to `query:location` or `array:location`), `latitude`, `longitude` (expressions referencing query item fields), `label` (template), `show-if`/`hide-if`
        - Example: `<marker-query query="markers" latitude="{location.latitude}" longitude="{location.longitude}" label="Asset: {location.name}" />`
    - **Component Methods** (requires `id` attribute):
      - `getMapState()`: Retrieve current map state (center and zoom position). Returns object with `center` (Location) and `zoom` (number).
        - Access: `component.captureCoordinates({id: 'my-id'}).getMapState()`
      - `setMapState({zoom: number, center: Location})`: Programmatically set map center and/or zoom level
        - Access: `component.captureCoordinates({id: 'my-id'}).setMapState({zoom: 12, center: new Location({longitude: -33.00, latitude: -10.00})})`
      - `scrollIntoView()`: Scroll until the component is visible in the view
    - **Usage Patterns:**
      - **Foreground capturing** (user sees map): `<capture-coordinates bind="my_location" label="My Location" />`
      - **Background capturing** (hidden, captures GPS automatically): `<capture-coordinates bind="my_location" show-if="false" />`
        - Use this pattern when you need GPS coordinates without showing the map UI. The location is captured automatically in the background.
      - **With markers**: `<capture-coordinates bind="current_location"><marker label="You are here" bind="current_location" /></capture-coordinates>`
      - **Accessing location data**: The bound variable is a `location` object with `latitude` and `longitude` properties (e.g., `view.my_location.latitude`, `view.my_location.longitude`)
    - **Notes:**
      - A marker will auto-generate at the bound location if no `<marker />` or `<marker-query />` is defined (unless `show-markers="false"`).
      - Location accuracy improves over time as GPS refines the position.
      - The component visually updated in Runtime version 4.82.0.
  - `display-image`: Display a static image
    - Properties: `src` (URL or path), `alt`, `width`, `height`, `fit` (`contain`, `cover`, `fill`)
  - `display-3d-model`: Display and interact with a 3D model
    - Properties: `src` (model URL), `width`, `height`, `camera-controls`
     - Events: `on-pick-mesh`
  - `html`: Embed HTML (local file from Assets or remote `https://` URL). Use display-image for static images.
    - Properties: `src` (local path e.g. `html/terms.html` or remote `https://` URL; format strings supported), `height` (px, default 50), `show-fullscreen-button` (default `false`), `show-if` / `hide-if`
    - Component methods (requires `id`): `component.html({ id: "…" }).on(command, callback)` (listen for messages), `post(command, ...params)` (send, blocking), `postNonBlocking(command, ...params)` (send, non-blocking), `deregister(command?)` (clear callbacks). Use `JourneyIFrameClient` inside the HTML for two-way communication. **Limitation**: Cannot `post` from view `init()`; use `on()` callback when HTML loads and responds with a message to receive data at init.
- `journey.photos`: Capture multiple photos sequentially
    - Properties: `field` (array), `value`, `label`, `required`, `disabled`, `max-count`, `max-width`, `max-height`
    - Events: `on-change`, `on-capture`
  - `journeyPrinter`: Print PDF files
    - Properties: `src` (PDF URL or field), `label`
    - Methods: `print()`. For programmatic print from JS: `JourneyPrinter.printPdf(arrayBufferOrBase64)` or `JourneyPrinter.printPdf(attachment.toArrayBuffer())`

### Query Components (bind to `query:model` or `array:model` variables)

- `object-list`: Non-selectable, selectable, or clickable list of items
    - Properties: `query` (binds to `query:model` or `array:model`), `bind` (selected object for selectable list), `label`, `empty-message`, `display` (template for list items)
    - Events: `on-select`, `on-press` (when item clicked via child `<action on-press="...">`)
    - Example (non-selectable): `<object-list query="all_items" label="All Items:" empty-message="There are no items" />`
    - Example (selectable): `<object-list query="all_items" bind="selected_item" label="All Items:" empty-message="There are no items" />`
    - Example (clickable, pass selected item to JS): `<object-list query="all_items" label="All Items:" empty-message="There are no items"><action on-press="navigate.link('view_item', $selection)" /></object-list>`
    - JS init: `view.all_items = DB.item.all();` or `view.all_items = DB.item.all().toArray();`
  - `object-table`: Display tabulated data from a query with high customizability
    - Properties: `query` (binds to `query:model` or `array:model`), `field` (selected row object), `columns` (array of column definitions), `sortable`, `filterable`, `empty-message`, `limit`, `controls` (`none`, `top`, `bottom`, `both`), `id` (required for `setState()`)
    - Events: `on-row-click`, `on-select`, `on-sort`, `on-filter`, `on-change`, `on-paste`, `on-state-change` / `on-state-changed`. Sub-components: `action`, `edit-typeahead` (`on-search`), `empty-action`, `header-action` → `on-press`
    - State: `init-state="$:initState()"` (sets initial state on load), `on-state-change="$:handler($state)"` (called when state changes). Programmatic: `component.objectTable({ id: "my-id" }).setState({ page: 1, search: "", filters: {}, sorting: [], fullscreen: false })`. State: `filters`, `search`, `limit`, `page`, `sorting`, `editing`, `selected`, `fullscreen`, `callouts` (use column `key` for init-state, not `column`).
    - Column properties: `heading`, `field` (data field), `display` (template), `align` (`left`, `right`, `center`), `sortable`, `width`
  - `object-repeat`: Display components per item in a query (repeats child components for each item)
    - Properties: `query` (binds to `query:model` or `array:model`), `field` (current item object), `empty-message`
    - Child components are repeated for each item in the query
  - `object-dropdown`: Select an item from a list using a query (see Input Components above)
  - `list`: A clickable list of items with high customizability (can be used as query component or button component)
    - Properties: `query` (optional, binds to `query:model` or `array:model`), `controls` (`none`, `top`, `bottom`, `both`), `limit` (items per page), `empty-message`, `display` (template), `id` (required for `setState()`)
    - Events: `on-press` (when item clicked)
    - State: `init-state="$:initState()"` (sets initial state on load; preserves pagination/search/selection when returning), `on-state-change="$:handler($state)"`. Programmatic: `component.list({ id: "my-id" }).setState({ page: 1, search: "", limit: 100, selectedItem: 1 })`. State: `search`, `limit`, `page`, `selectedItem` (1-based).
    - Methods: `clearSearch()`, `nextPage()`, `previousPage()`, `selectItem(headerText)`

### Button Components

- `button`: Click a button (triggers JavaScript handler)
    - Properties: `label`, `icon`, `style` (`solid`, `outline`, `text`), `color`, `disabled`, `validate` (default `true`), `type` (`normal`, `primary`), `subtext`
    - Events: `on-press` (binds to JavaScript function), `on-long-press`
    - Example: `<button label="Home" on-press="$:navigateHome()" icon="fa-home" validate="false" />`
  - `button-group`: Click a button from a group
    - Properties: `buttons` (array of button configs with `label`, `icon`, `on-press`), `style`, `disabled`, `mode` (e.g. `column`)
    - Events: `on-press` (receives selected button index)

### Data Display Components

- `info-table`: Display key-value pairs
    - Properties: `data` (array of `{key, value}` objects or object with key-value pairs), `label`, `columns` (for multi-column layout)
  - `object-table`: Display tabulated data (see Query Components above)
  - `list`: Display data in a list (see Query Components above)
  - `PhotonSync`: Transfer data while offline
    - Properties: `label`, `disabled`
    - Events: `on-sync-start`, `on-sync-complete`, `on-sync-error`
  - `power-bi`: Embed a Power BI chart
    - Properties: `src` (Power BI embed URL), `width`, `height`

### Layout Components

- `columns`: Display one or more columns to divide the view horizontally
    - Properties: `spacing`, `align` (`center`, `fullwidth`)
    - Child: `<column>` elements with `align` (`center`, `fullwidth`), `show-if` / `hide-if`
  - `grid`: Divide the view horizontally and vertically in a grid
    - Properties: `column-count`, `column-min-width`, `column-order` (`left-to-right`, `right-to-left`)
    - Child: `<cell>` elements containing components
  - `sidebar`: Indicate sections of a larger workflow
    - Properties: `steps` (array of step configs), `current-step` (index), `label` (for each step)
  - `object-repeat`: Display components per item (see Query Components above, also used for layout)

### Layer Components (overlays/modals)

- `dialog`: Display text or components in an overlay
    - Three types of dialogs:
      1. **Simple Dialog**: Display information without requiring user decision. Dismissed by primary button, Esc key, or back button. Use sparingly due to interruptive nature.
         - Properties: `title`, `subtext` (or `label`), `submit-text` (button label)
         - Example: `<dialog id="success-dialog" title="Success" subtext="Operation completed."/>`
      2. **Confirmation Dialog**: Prompt user to confirm or cancel a decision. Typically has two options (primary action and cancel).
         - Properties: `title`, `subtext`, `submit-text` (primary button), `cancel-text` (optional), `on-submit`, `on-cancel`
         - Events: `on-submit` (binds to function), `on-cancel` (binds to function)
         - Example: `<dialog id="confirm-dialog" title="Delete?" submit-text="Delete" subtext="Are you sure?" on-submit="$:handleDelete()" on-cancel="$:handleCancel()"/>`
      3. **Composition Dialog**: Embed other UI components within the dialog for complex user input. Can contain any UI components in `<body>` section.
         - Structure: `<dialog><body>...</body><button-group>...</button-group></dialog>`
         - Properties: `title`, child components in `<body>` section, buttons in `<button-group>` section
         - Example: `<dialog id="input-dialog" title="Enter Details"><body><text-input label="Name" bind="name"/></body><button-group><button label="Cancel" on-press="$:onCancel()"/><button label="Save" on-press="$:onSave()"/></button-group></dialog>`
    - Common Properties: `show` (boolean, controls visibility), `id` (for JavaScript access), `title`
    - Events: `on-close`, `on-submit`, `on-cancel` (varies by dialog type)
    - Methods: `show()`, `hide()` - Access via `component.dialog({id: "dialog-id"}).show()` in JavaScript
  - `actionSheet`: Select from menu items after triggering an action
    - Properties: `show` (boolean), `title`, `options` (array of `{label, on-press}` objects), `cancel-label`
    - Events: `on-select`, `on-cancel`
    - Methods: `show()`, `hide()`
  - `optionList`: Select from a list of options after triggering an action
    - Properties: `show` (boolean), `title`, `options` (array of option configs), `searchable`
    - Events: `on-select`, `on-cancel`
    - Methods: `show()`, `hide()`
  - `context-menu`: Select menu items in the top-right corner of the app
    - Properties: `items` (array of menu item configs with `label`, `icon`, `on-press`), `show` (boolean)
    - Events: `on-select`
  - `navigation` (Navigation drawer): List of main navigation items in the app
    - Properties: `items` (array of nav item configs), `selected-item` (current selection), `show` (boolean)
    - Events: `on-select`
  - `notification`: Banner-style text notification with buttons
    - Properties: `show` (boolean), `title`, `message`, `type` (`info`, `success`, `warning`, `error`), `duration` (auto-hide time), `buttons` (array of button configs)
    - Events: `on-close`, `on-button-press`
    - Methods: `show()`, `hide()`

### Presentation Components

- `heading`: Display header text
    - Properties: `text`, `level` (`1`-`6`), `style`, `align` (`left`, `center`, `right`)
  - `info`: Display paragraph text
    - Properties: `text`, `style`, `align` (`left`, `center`, `right`), `format` (`plain`, `html`, `markdown`)
  - `icons`: Display icons within UI components
    - Properties: `name` (icon name), `size`, `color`, `style`
  - `card`: Display content about a single topic
    - Properties: `title`, `subtitle`, `image`, `actions` (array of action buttons)
    - Child components: Any UI components can be nested inside

### JS/TS Events

Event attributes specify a JavaScript function to call when triggered. Syntax: `on-press="$:myJSFunction()"` (the `$:` prefix invokes JS/TS from XML). Summary of events per component:
  - **button**: `on-press`
  - **capture-coordinates**: `on-change`, `on-location`
  - **capture-file**: `on-change`
  - **capture-photo**: `on-change`, `on-capture`
  - **capture-signature**: `on-change`
  - **date-input**, **datetime-input**, **time-input**: `on-change`
  - **dialog**: `on-cancel`, `on-submit`
  - **display-3d-model**: `on-pick-mesh`
  - **marker** / **marker-query** (in capture/display-coordinates): `on-press`
  - **multiple-choice-checklist**, **object-dropdown**, **single-choice-dropdown**, **single-choice-radio**, **text-input**, **toggle**: `on-change`
  - **object-table**: `on-change`, `on-paste`, `on-state-change` / `on-state-changed` (plus `on-row-click`, `on-select`, `on-sort`, `on-filter`)
  - **object-table** sub-components: `action`, `edit-typeahead` (`on-search`), `empty-action`, `header-action` → `on-press`
  - **object-list** `action`, **list-item** `action`, **context-menu** `item`, **navigation** `general-section` `item`: `on-press`
  - **scan-barcode**: `on-change`, `on-scan`
  - **view**: `on-back`, `on-navigate`

### Component Usage Notes

- Query components (`object-list`, `object-table`, `object-repeat`, `object-dropdown`) bind to `query:model` or `array:model` variables. Input components bind to object fields with `field="model.field_name"` or controller variables with `value="view.variable_name"`.
- **Binding**: Use `bind` for component data; some components use `field` or `value`. **Visibility**: Use `show-if` or `hide-if` on most components; layer components use `show` and `show()`/`hide()` methods (see Show / Hide above).
- Event handlers: use `on-press` (not `on-click`) for buttons; use `$:` prefix to call JS from XML: `on-press="$:view.handleClick()"`. Components can be shown/hidden with `show="{view.isVisible}"`, `show-if`, or `hide-if`.
- Data binding: `{expression}` in XML attributes and text content. Display templates: `{field_name}` for object fields, e.g. `<display>{name} - {id}</display>`. Layer components are controlled via `show` and have `show()`/`hide()` from JavaScript.
- **Managing Component State**: `object-table` and `list` maintain internal state (pagination, search, selection, sorting). Use (1) `on-state-change="$:handler($state)"`, (2) `init-state="$:initState()"` for initial state on load, (3) `component.objectTable({ id: "…" }).setState({ … })` or `component.list({ id: "…" }).setState({ … })` for programmatic updates. Requires `id` on component for `setState()`. Prefer `init-state`; use `setState()` when state must change after load.
- For more examples and methods: [All UI Components](https://docs.journeyapps.com/reference/build/ui-components/all-ui-components) and per-component pages.

## JS/TS APIs
- **component**: Interact with UI components programmatically. Requires `id` on the component. Examples: `component.dialog({ id: "…" }).show()`, `component.objectTable({ id: "…" }).setState({ … })`, `component.list({ id: "…" }).setState({ … })`, `component.captureCoordinates({ id: "…" }).getMapState()`, `component.textInput({ id: "…" }).focus()`, `component.html({ id: "…" }).on(command, callback)` / `post()` / `postNonBlocking()` / `deregister()`, `component.sidebarItem()`.
- **journey**: Platform APIs. Sub-APIs: `journey.config`, `journey.container`, `journey.device`, `journey.diagnostics`, `journey.dialog`, `journey.files`, `journey.hardware`, `journey.photos`, `journey.runtime`, `journey.sensors`, `journey.viewStack`. Also: `journey.env` (deployment info), `journey.locale`, `journey.synchronize()`, `journey.theme` (get/set: `light`, `dark`), `journey.leaveApp({ keepData: true })`. Deprecated: `journey.server` → use `journey.env`.
- **journey.config**: Theme configuration. `journey.config.setTheme("admin")`, `journey.config.getThemes()` (available names), `journey.config.getTheme()` (current), `journey.config.getComputedThemes()`, `journey.config.getComputedTheme()` (full computed config for debugging).
- **journey.dialog**: `journey.dialog.simple({ title, message, okButton })`, `journey.dialog.confirm({ title, message, okButton, cancelButton })`, `journey.dialog.input({ title, message, saveButton, cancelButton, inputLabel, inputType, inputValue })`, `journey.dialog.error({ title, message, okButton })`.
- **journey.files**: `journey.files.saveFile(data, filename)` (Desktop/Web only), `journey.files.viewFile(attachment, filename)`, `journey.files.openFileExternally(attachment)` (not Web). Ensure attachment is synced before viewFile/openFileExternally.
- **user**: Global variable for the current enrolled user. Use to associate created objects: `obj.lnk_user = user; obj.save();`
- **CSV**: `CSV.stringify(source, options)` (options: `heading`, `delimiter`), `CSV.parse(source, options)`. Replaces deprecated `generateCSV`.
- **Attachment**: Create and work with attachment objects. Use with `journey.files` and ORM `attachment` field types.
- **JourneyPrinter**: `JourneyPrinter.getCapabilities()`, `JourneyPrinter.printPdf(arrayBufferOrBase64)`, `JourneyPrinter.generatePdf(htmlString, options)` (Desktop only).
- **PhotonSync**: Offline data transfer. UI component + JS API.
- **Other APIs**: Bluetooth (Beta), Broadcast, HardwareBarcode, KeyboardBarcode, NFC, SerialPort, ShortcutManager, TCPSocket.

## Integration
- **HTTP requests (Fetch API)**: Use `fetch(url, options)` for external HTTP requests. Promise-based. **Caveats**: CORS applies; `fetch()` does NOT reject on HTTP 4xx/5xx (only on network failure)—check `response.ok`; no cookies sent by default. **iOS**: HTTP disabled from Container v4.27 (ATS); use HTTPS only. Auth: `fetch.Auth.basic(user, pass)` for Basic auth header.
- **Opening external links/apps**: `external.uri(url)` (open URL in browser), `external.call(phoneNumber)` (dial), `external.sms(phoneNumber)` (draft SMS). **Maps**: `external.maps.display(location)` (show on map), `external.maps.navigate(dest)` or `navigate(start, dest)` (turn-by-turn). Platform: `journey.device.platform` (`'iOS'` | `'Android'` | `'Web'`). Open other containers: `external.uri('acme:///open')` (Container 20.6.1+, Runtime 4.76.0+).
- **Barcode scanning**: `scan-barcode` component, HardwareBarcode, KeyboardBarcode.
- **JourneyApps Print (Android)**: **Not recommended**—use SerialPort for Zebra Bluetooth printers instead. Legacy ZPL/deep-link approach.

## Data Model & ORM Basics (DB object)
- All persistence and queries MUST go through the JourneyApps ORM via the global `DB` object. No direct SQL or alternative storage layers are allowed.
- Each model in `schema.xml` is exposed as `DB.<model_name>` (for example, `DB.client_config`, `DB.mobileuser`).
- **Schema structure**:
  - `<model>`: `name` (required), `label` (required), `classification` (optional: `sensitive` or `standard`; `sensitive` shortens audit log retention for GDPR). Nested: `field`, `belongs-to`, `has-many`, `index`, `display` (default display format for lists, e.g. `{name} - {id}`).
  - `<field>`: `name`, `label`, `type` (required). Types: `integer`, `number`, `text` (subtypes: `text:email`, `text:name`, `text:phone-number`, `text:paragraph`, etc.), `date`, `datetime`, `location`, `single-choice`/`single-choice-integer`, `boolean`, `multiple-choice`/`multiple-choice-integer`, `photo`, `signature`, `track`, `attachment` (requires `media` attribute).
- Creating objects (ES5 only):
  - `var user = DB.mobileuser.create();`
  - `user.mobile_number = '1234567890';`
  - `user.sync_pending = true;`
  - `user.save();    // persists locally and syncs according to data rules`
- Querying objects (queries use placeholder syntax `"field = ?"` with arguments):
  - List all: `DB.mobileuser.all();`
  - Find first: `DB.mobileuser.first();` or `DB.mobileuser.first("mobile_number = ?", msisdn);`
  - Filter: `DB.mobileuser.where("mobile_number = ?", msisdn);`
  - Count: `DB.mobileuser.all().count();` or `DB.mobileuser.where("sync_pending = ?", true).count();`
  - Sort: `DB.mobileuser.all().orderBy("date_modified");` (ascending) or `.orderBy("-date_modified")` (descending)
  - Multiple sort fields: `.orderBy("field1", "field2")`
  - Limit results: `.limit(10)`
  - Skip results: `.skip(5)` (useful for pagination with `.limit()`)
  - Chain queries: `DB.mobileuser.where("sync_pending = ?", true).orderBy("date_modified").limit(10);`
  - Complex conditions: `DB.asset.where("make = ? and model = ?", "Nokia", "5800");`
  - Operators: `=`, `!=`, `>`, `<`, `>=`, `<=` for numbers; `starts with ?`, `contains ?` for strings (case-insensitive)
  - Multiple values: `DB.asset.where("make in ?", ["Nokia", "Samsung"]);` or `not in ?`
  - Delete all matching: `DB.asset.where("archived = ?", true).destroyAll();`
- Relationships (from `belongs-to` / `has-many` in `schema.xml`):
  - **IMPORTANT**: When a child model has a `belongs-to` relationship, the parent model SHOULD have a corresponding `has-many` relationship with `inverse-of` defined. This enables the preferred relationship-based query syntax.
  - `belongs-to`: `model` (required), `name` (optional; defaults to model name). Use `name` when the relationship name differs from the model (e.g. `lnk_facility`).
  - `has-many`: `model` (required), `name` (required; e.g. pluralized: `assets`), `inverse-of` (optional but required when multiple relationships exist between the same two models).
  - `belongs-to` example:
    - Schema: `<belongs-to name="lnk_facility" model="facility"/>`
    - Access parent object: `var facility = user.lnk_facility;` (direct property access)
    - Access parent via method: `var facility = user.household();` (if relationship name is "household")
    - Set relationship: `user.lnk_facility = facilityObj;` or `user.household(facilityObj);`
    - Example: If `mobileuser` belongs to `facility`, then `var facility = user.lnk_facility;` gets the facility
  - `has-many` relationships:
    - Schema: `<has-many name="ref_sync_users" model="sync_user" inverse-of="lnk_mobileuser"/>`
    - **PREFERRED**: Access children through relationship: `var syncUsers = user.ref_sync_users.toArray();` (use relationship syntax)
    - Access children as query: `var syncUsers = user.ref_sync_users;` (returns a Query object, not executed yet)
    - Get all children: `user.ref_sync_users.all();` or `user.ref_sync_users.toArray();`
    - Filter children: `user.ref_sync_users.where("status = ?", "active").all();`
    - Example: If `facility` has-many `mobileuser` (named "members"), then `facility.members` is a query
    - **AVOID**: Manual queries when relationship exists - Instead of `DB.sensor.where("lnk_asset_immovable = ?", asset).toArray()`, use `asset.ref_sensors.toArray()` (requires `has-many` relationship defined in schema)
  - Querying through relationships:
    - Filter on related objects: `building.assets.where("make = ?", "Nokia");` (filters assets belonging to building)
    - Access parent from child: `var household = member.household();` (if member belongs-to household)
    - Access children from parent: `var members = household.members;` (if household has-many members)
    - **Best Practice**: Always use relationship syntax (`parent.ref_children`) rather than manual queries (`DB.child.where("lnk_parent = ?", parent)`) when the relationship is defined in schema.xml
  - Eager loading related objects (performance optimization):
    - Use `.include()` to load belongs-to relationships in a single query: `DB.person.all().include("city").toArray();`
    - Nested includes: `DB.person.all().include("city.province.country").toArray();`
    - Multiple includes: `DB.person.all().include("city", "company").toArray();`
    - Without include, each relationship access triggers a separate query (slow for loops)
- Working with query results:
  - Queries are lazy - not executed until displayed in view or methods like `.toArray()`, `.first()`, `.count()`, `.forEach()` are called
  - Convert to array: `var users = DB.mobileuser.all().toArray();` (creates a JavaScript array)
  - Iterate with forEach: `DB.mobileuser.all().forEach(function(user) { console.log(user.mobile_number); });`
  - Loop through array: `var users = DB.mobileuser.all().toArray(); for (var i = 0; i < users.length; i++) { ... }`
  - If modifying objects in a loop, must call `.save()` manually: `users[i].field = value; users[i].save();`
- **App Indexes**: Define indexes in `schema.xml` with `<index on="field" />` or `<index on="field1,field2" name="by_name" />` to speed up queries, especially when filtering large result sets. Use `query.explain()` (e.g. `JSON.stringify(DB.asset.where("make = ? and model = ?", "Apple", "iPad").explain())`) to debug which index is used. For Backend API/CloudCode/OnlineDB, enable `cloud_indexes` feature flag in OXIDE.
- Object lifecycle:
  - New objects: `var obj = DB.some_model.create();` then set fields and `obj.save();`
  - Create with initial values: `var obj = DB.person.create({name: 'John', age: 30});`
  - Existing objects: modify fields directly and call `save()` again.
  - Deletion: `obj.destroy();` (must respect data rules / ACLs).
  - Batch operations: Multiple `save()` or `destroy()` calls are automatically batched (recommended to clear every 1000 operations)
- Access control / data rules:
  - Data rules may prevent reading or writing certain objects. When access is denied, `save()` may throw (e.g. "Access denied") and queries will silently exclude restricted records.
  - All logic MUST assume that queries may return an empty set due to ACLs or sync filters.

## Allowed Patterns
- Use ONLY ECMAScript 5 (no ES6+ features such as `let`, `const`, arrow functions, classes, template literals, `async/await`, etc.) in `.js` files under `mobile/` and `cloudcode/`.
- Use the JourneyApps ORM via the `DB` static object for all data access:
  - CRUD via `create()`, `save()`, `destroy()`, and query builders like `where()`, `first()`, `all()`, `orderBy()`, `limit()`, `skip()`, and `count()`.
  - Query syntax uses placeholder format: `DB.model.where("field = ?", value)` (not `where('field', '=', value)`).
  - Navigate relationships using `belongs-to` and `has-many` fields defined in `schema.xml`:
    - Access parent: `obj.lnk_facility` or `obj.household()` (method call for belongs-to)
    - Access children: `obj.ref_assets` (returns Query) or `obj.ref_assets.all()` (executes query)
    - Filter children: `obj.ref_assets.where("status = ?", "active").all()`
  - Use `.include()` to eagerly load related objects when iterating to avoid N+1 query problems.
  - Convert queries to arrays with `.toArray()` when needed, or iterate with `.forEach()`.
- Use view controllers to implement UI logic:
  - Define logic in `init()`, `on_show()`, button handlers, etc. using plain ES5 and the JourneyApps view lifecycle.
  - Bind view XML to controller variables and object fields, following JourneyApps syntax basics.
  - View variables can be of type `query:model` (auto-reloads) or `array:model` (static, for unsaved objects or complex lists).
- Use CloudCode for server-side or integration logic where appropriate:
  - Long-running or integration tasks go into `cloudcode/*` directories.
  - When calling CloudCode from the app, use the documented JourneyApps APIs (for example, `CloudCode.call(...)`) and handle failures gracefully.
- Use console logging for diagnostics only (`console.log`, `console.error`) and keep noisy logging out of production-critical paths where possible.

## Deprecated (use modern replacements)
- `menu` → `button-group`
- `confirmDialog` → `journey.dialog.confirm`
- Legacy `dialog` API → `journey.dialog.simple`
- `generateCSV` → `CSV`
- `saveFile` → `journey.files.saveFile`
- button/object-table v1/v2 → use v3
- Access Control Rules, Sync Rules v1 → Data Rules (`data_rules.xml`) or Sync Rules v2
- Global View (app.xml), Linking Views → use `navigate.x` and Navigation component

## Disallowed Patterns
- Do NOT use TypeScript in this project (only JavaScript, ES5 syntax).
- Do NOT import or rely on external JavaScript / Node packages in mobile app code:
  - No `require()` / `import` of third-party modules in `mobile/` code.
  - No custom bundlers or package managers for app-side JavaScript.
- Do NOT execute direct SQL or access the underlying database engine:
  - No raw queries, no direct table access, no use of any SQL dialect. All data access MUST go through the `DB` ORM.
- Do NOT access the local or server file system directly from app JavaScript:
  - No `fs` module, no absolute/relative path reads or writes from app code.
  - File / photo / attachment handling MUST use JourneyApps field types (`photo`, `attachment`, etc.) and ORM methods.
- Do NOT rely on Node.js core modules in mobile app code (e.g. `fs`, `net`, `tls`, `child_process`, etc.).
- Do NOT store secrets, API keys, or credentials in mobile JavaScript:
  - Secrets MUST be kept in CloudCode configuration or other secure server-side locations provided by JourneyApps.
- Do NOT reference or instruct usage of JourneyApps Studio or the Oxide IDE in helper output (only describe platform behavior and APIs).

## Relationship Examples (based on schema.xml patterns)
- Example 1 - Accessing parent (belongs-to):
  - Schema: `<belongs-to name="lnk_facility" model="facility"/>` in `mobileuser` model
  - Code: `var user = DB.mobileuser.first(); var facility = user.lnk_facility;`
  - If relationship name matches model: `var household = member.household();` (method call)
- Example 2 - Accessing children (has-many):
  - Schema: `<has-many name="ref_sync_users" model="sync_user" inverse-of="lnk_mobileuser"/>` in `mobileuser` model
  - Code: `var user = DB.mobileuser.first(); var syncUsers = user.ref_sync_users.all();`
  - Filter children: `var activeSyncUsers = user.ref_sync_users.where("status = ?", "active").all();`
- Example 3 - Querying through relationships:
  - Get all assets for a building: `var building = DB.building.first(); var assets = building.assets.all();`
  - Filter assets by make: `var nokiaAssets = building.assets.where("make = ?", "Nokia").all();`
- Example 4 - Eager loading (performance):
  - Without include (slow - N+1 queries): `var people = DB.person.all().toArray(); people.forEach(function(p) { console.log(p.city().name); });`
  - With include (fast - single query): `var people = DB.person.all().include("city").toArray(); people.forEach(function(p) { console.log(p.city().name); });`
- Example 5 - Setting relationships: When creating use `user.lnk_facility = facilityObj; user.save();` or `member.household(facilityObj); member.save();`

## General Conventions for This Repo
- Treat `schema.xml` as the single source of truth for models, fields, and relationships. All ORM usage must align with it.
- Keep business logic in JavaScript controllers and CloudCode, not in view XML.
- Prefer small, composable functions over large monolithic handlers to keep app logic maintainable.
- When iterating over query results and accessing related objects, use `.include()` to avoid performance issues.
- Use `query:model` type in view XML for auto-reloading lists, use `array:model` for unsaved objects or complex filtered lists.

## Additional Practical Rules
- **Runtime / Container versioning:** Runtime selection is app-controlled from Container 4.56+ behavior changes; some APIs/features are version-gated. Always check documented version compatibility before using new attributes or methods.
- **Platform and plan gating:** Several APIs/components are Enterprise-only and/or platform-limited (e.g., BLE, HardwareBarcode, SerialPort, TCPSocket, PhotonSync). Always gate usage with capability checks and `journey.device.platform` where relevant.
- **Push notifications:** Notification models must relate to the mobile user model. Some notification behavior/properties are platform-specific (notably iOS-only behavior); avoid assuming parity across Web/Android/iOS.
- **Data Rules nuances:** Data ACLs are allow-only (no explicit deny); attachment binaries are not synced offline (online access required to download); rules apply to objects referencing attachments, not attachment blobs directly.
- **Data bucket modeling:** For grouped bucket patterns, objects in a bucket group must maintain direct `belongs-to` links to the root object used for scoping; model relationship design affects both security and sync performance.
- **Backend API constraints:** Enforce HTTPS + auth for every call; treat unknown response fields as forwards-compatible; use JSON API v4 conventions (`PATCH` for partial updates, lowercase UUIDs for object IDs where required).
- **File and media APIs:** `journey.files.saveFile` is Desktop/Web only; `openFileExternally` is not Web; attachment operations should assume sync/online prerequisites before opening externally.
- **Location and sensors:** altitude / vertical accuracy can be unavailable on many devices (including common Android devices). Code must gracefully handle partial location payloads.
- **Feature flags and compatibility:** Voice command automation, component method support, style attributes, and certain input/display capabilities are introduced in specific runtime/container versions. Prefer explicit compatibility guards for optional UX features.
- **TypeScript-only docs in this JS repo:** Recursive crawl includes TypeScript/app-package docs; this project remains ES5 JavaScript for `mobile/` and `cloudcode/`. Do not adopt TS-only patterns in app code unless explicitly migrating project standards.

