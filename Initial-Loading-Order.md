The Variations Template Theme loads additional information outside the typical WordPress theme process.

1. Child theme's `functions.php` is loaded (if needed).
2. VTT's `functions.php` is loaded.
	1. The Mobile Support is loaded.
	2. The Config object is initialized.
	3. The Theme Customizer controls are loaded.
	4. All VTT hooks and functions are declared.
	5. The config data is loaded.
		1. The database is checked to insure the current `vtt-db-version` in the database matches the current theme's `VTT_DB_VERSION`.  If not, then steps are taken to update the database.
		2. The search folders are added.  These are the folders that VTT will search to find variations and other various files.
			- **ACTION:** [vtt-search-folders](http://github.com/clas-web/variations-template-theme/wiki/hooks#vtt-search-folders)
		3. The list of valid variations are filtered.
			- **FILTER:** [vtt-valid-variations](http://github.com/clas-web/variations-template-theme/wiki/hooks#vtt-valid-variations)
		4. The search folders are examined for variations within a variations folder.  Each folder within the variations folder is considered a variation.
		5. The list of variations are filtered to only the valid variations determined earlier.
		6. The current variation is detected using the the `vtt-variation` value in the theme_mods.  If no `vtt-variation` exists, then the first variation in the variation list is used.  If no variations are in the filtered list, then default is used.
		7. The `functions.php` of each variation is loaded.
		8. The `vtt-update-db` action is called to allow any varitions to update the database, if needed.
			- **ACTION:** [vtt-update-db](http://github.com/clas-web/variations-template-theme/wiki/hooks#vtt-update-db)
		9. The config data is loaded and filtered.  Config data is not saved to theme_mods and takes precendence over any conflicting data in the database.
			- **FILTER:** [vtt-config](http://github.com/clas-web/variations-template-theme/wiki/hooks#vtt-config)
		10. The options data is loaded and filtered.  Options data is saved to theme_mods and usually editable through an admin interface or the Theme Customizer.
			- **FILTER:** [vtt-options](http://github.com/clas-web/variations-template-theme/wiki/hooks#vtt-options)
		11. The options and config data are merged, with config data taking precendence over options.
