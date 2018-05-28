### Config

The config class can be accessed through the `$vtt_config` global variable.  The Config class contains all the configuration data for the current theme and selected variation, as well as many related functions.  

### Mobile Support

The mobile support class can be accessed through the `$vtt_mobile_support` global variable.  The Mobile Support class uses the [Mobile Detect library](http://mobiledetect.net/) in order to determine if the browser is for a mobile device, specially a phone.  Additionally, if `?mobile` or `?full` is added to the url, the returned value is affected.

The global variable gives access to several valuable mobile information:

- `is_mobile`: True if the browser is a mobile phone device.
- `use_mobile_site`: True if the mobile site should be shown, either because the device is a mobile phone or the `?mobile` has been set in the url.
- `device_type`: The type of device (`phone`, `tablet`, or `computer`).


### Categories Walker

An altered version of the WordPress Walker_Category classes with additional classes used for custom CSS.

### Theme Customizer

Several custom Theme customizer controls are included with the VTT.

- ***Variation:*** Allows for the selection of the current variation.
- ***Color Picker Alpha:*** A custom color picker that allow for rgba value.
- ***Header Image Type:*** Allows image or slider type headers constrained to the content width or stretched to full window width.  Also allows header image to be set only on the home page.
- ***Header Title Position:*** The default variation contains a control for moving the title box for the header to various positions, such as 'top left', 'above center', or 'bottom right'.  