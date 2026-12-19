## Table Validations

The table validation ensures that all tables are configured properly and gives you hints
what configuration or assets are missing or should be adjusted. 
If specific validators do not apply to your VPin,
you can disable them in the preferences. Additionally, you can disable validations
for every table. A red icon in front of a table indicates that an issue was found. Select the table, check the
footer information and take the required action. Tables without issues have no icon by default. You can enable a green
check mark for them in the [client settings](https://github.com/syd711/vpin-studio/wiki/VPin-Studio-Preferences#client-settings).

### Available Validators

The validators currently cover, among others:

- VPX file and ROM existence/validity
- VR room enabled but not supported by the table (or vice versa)
- missing directb2s (backglass), PUP pack, DMD folder or script files
- missing per-screen assets (Audio, Apron/Menu, GameInfo, GameHelp, Topper, Backglass, DMD, PlayField, Loading,
  Wheel, Logo)
- Virtual Pinball Spreadsheet mapping, and ALT Color/ALT Sound/PUP pack availability according to the VPS entry
- force-stereo configuration issues
- Serum colorizations of VPX 10.9 tables that only have a `.cRZ` file: VPX 10.9 only loads `.cROMc` files (see
  [VPX 10.9](https://github.com/syd711/vpin-studio/wiki/VPX-10.8.1-Migration#setup-hints))
- a missing **Controller.stop** call in the table's exit script (see
  [Highscores are not written](https://github.com/syd711/vpin-studio/wiki/Highscores-are-not-written---Controller.stop-Function))
- mismatched NVOffset values between tables that share the same ROM
- missing music files

Which of these validators run, and whether they run per-table or globally, can be configured in the preferences and
per table.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/validation-error.png?raw=true" width="600" />

_Validation Issue Example_

The validation state can be resetted by pressing the "Validate" button. This will reset
the previously dismissed messages.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/table-validate.png?raw=true" width="600" />
