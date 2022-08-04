Here's a basic Style Guide when working on this project:

# General Guidelines
### Logging
Please log any relevant information to the RagePluginHook.log file using this code:
`Game.LogTrivial("YOBBINCALLOUTS: <message to log>.");`

### Commenting
Please comment liberally.

### Letter Case
So, when I started coding, I never used CamelCase. Therefore, most of the code simply capitalizes each word in an identifier (i.e., `CamelCase`).
This is bad. I apologize. Personally, I don't really care, however would prefer if you keep it consistent.

### Methods
For methods that either are only used a handfull of times in one Callout, or require significant changes depending on the callout, feel free to make helper methods within the callout itself.

For methods that could have siginficant utility in other callouts with minimal changes, consider creating a helper function in `CallHandler.cs`. Check out [the guide to Helper Functions](https://github.com/YobB1n/YobbinCallouts/wiki/Helper-Functions-Guide) for more info.

# Callouts
### Naming Callouts
* In the `CalloutInfo` attribute at the start of each callout, the name should be typed out **with spaces and proper capitalization.**
Example: `[CalloutInfo("Hospital Emergency", CalloutProbability.High)]`
* In the Class Name, the callout should be typed out as **one word with each word being capitalized.**

Example: `HospitalEmergency`

### Adding Callouts to the INI File
* In `Config.cs`, Callouts should be placed in the `Callouts` section.
* The name of the variable should be the same as the name of the class.
* The description of the Callout (as it appears in the INI File) should be the same as the name in the CalloutInfo attribute.
* All callouts should be set to `true` by default.

Example: `public static readonly bool HospitalEmergency = INIFile.ReadBoolean("Callouts", "Hospital Emergency", true);`

### Registering Callouts in the EntryPoint Class
* In `Main.cs`, Callouts should be registered by LSPDFR in the `RegisterCallouts()` method.

Example: `if (Config.HospitalEmergency || !Config.INIFile.Exists()) Functions.RegisterCallout(typeof(Callouts.HospitalEmergency));`

### Creating Callouts
Please refer to the [Callout Template.](https://github.com/YobB1n/YobbinCallouts/wiki/Callout-Template)

### Color Conventions
Colors should be assigned via the following conventions:
* **Red - **active suspects or emergencies.
* **Blue -**victims, witnesses, bystanders, civillians.
* **Yellow -**general locations (i.e. search areas)
* **Orange -**search locations for suspects, evidence, or other "red" items
* **Green -**the player
* **Purple -**any other special items of interest/objects, not covered above.