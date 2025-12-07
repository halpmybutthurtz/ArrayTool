#Adamson ArrayTool

Tool for importing .bpt files to view cabinet metadata, toggle stack pin configurations, and assign cabling per cabinet. Export to XML for future editing or to share with others.

##Features
- Supports all active, E, and S series line arrays and subwoofers.
- Meta data shows all current data from user sheet, plus span and spacing for sub arrays
- Subs indicate front or rear
- Stack pin toggle per cabinet
- Power/Data/Analog cabling assignment in color groups and numbered for cabling order
- Hybrid option to set all current row to the same color group
- Hotkeys 1-9 for color selection
- NL8/NL4 column only for E/S series
- Cable limit set at 6 for data and 208v for power, can be bypassed via toggle
- UI follows design language of FletcherMachine and uses same assets

##Save formats
- A master XML can be saved which will contain the stack pin toggle and cable assignment information, which can be loaded to continue work later
- Each array can be exported as a "Cabinet XML" individually
    - Only one may be loaded at a time
    - It will be loaded in a read-only state
    - The idea is that it is shared with PA techs. Only one can be viewed at a time so they can't accidentally be looking at the data for the wrong hang


###.bpt and Master XML are optimized for desktop but useable on mobile. Cabinet XML view is pretty optimized for mobile.

See example files.

##Future features
- Loom mode to automatically assign cabing based on user defined cable limits
- Icons to indicate beam/frame configurations
- Improved logic for passive cabinets to support pin rotations, whether via cable or cabinet connectors
- More colors - some UI element to support dual colors per circuit
- Hole position for single point hangs
