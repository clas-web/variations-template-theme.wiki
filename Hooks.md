### vtt-search-folders
- ***Type:*** action
- ***File:*** classes/config.php
- ***Function:*** Config::init

### vtt-valid-variations
- ***Type:*** filter
- ***File:*** classes/config.php
- ***Function:*** Config::init
- ***Input:*** 
	- ***$options:*** The valid variations, default is default and dark.
- ***Output:*** The valid variations that are selectable in the the Theme Customizer.

### vtt-update-db
- ***Type:*** action
- ***File:*** classes/config.php
- ***Function:*** Config::init

### vtt-config
- ***Type:*** filter
- ***File:*** classes/config.php
- ***Function:*** Config::init
- ***Input:*** 
	- ***$options:*** The theme's / variation's default config data.
- ***Output:*** The complete theme's / variation's default config data.

### vtt-options
- ***Type:*** filter
- ***File:*** classes/config.php
- ***Function:*** Config::init
- ***Input:*** 
	- ***$options:*** The theme's / variation's default options.
- ***Output:*** The complete theme's / variation's default options.

### vtt-main-template-parts
- ***Type:*** filter
- ***File:*** templates/page.php
- ***Function:*** none
- ***Input:*** 
	- ***$options:*** The template parts to display.  The default parts are header, main, and footer.
- ***Output:*** The template parts to display.

### vtt-queried-object-type
- ***Type:*** filter
- ***File:*** functions.php
- ***Function:*** vtt_get_queried_object_type
- ***Input:*** 
	- ***$object_type:*** The determined queried object type of the current displayed page.
- ***Output:*** The filtered queried object type.