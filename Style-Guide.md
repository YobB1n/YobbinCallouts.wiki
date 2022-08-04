Here's a basic Style Guide when working on this project:
# Callouts
### Naming Callouts
* In the `CalloutInfo` attribute at the start of each callout, the name should be typed out **with spaces and proper capitalization.**
Example: `[CalloutInfo("Hospital Emergency", CalloutProbability.High)]`
* In the Class Name, the callout should be typed out as **one word with each word being capitalized.**
<br>
Example: `HospitalEmergency`

### Adding Callouts to the INI File
* In `Config.cs`, Callouts should be placed in the `Callouts` section.
* The name of the variable should be the same as the name of the class.
* The description of the Callout (as it appears in the INI File) should be the same as the name in the CalloutInfo attribute.
* All callouts should be set to `true` by default.
<br>
Example: `public static readonly bool HospitalEmergency = INIFile.ReadBoolean("Callouts", "Hospital Emergency", true);`

### Registering Callouts in the EntryPoint Class
* In `Main.cs`, Callouts should be registered by LSPDFR in the `RegisterCallouts()` method.
<br>
Example: `if (Config.HospitalEmergency || !Config.INIFile.Exists()) Functions.RegisterCallout(typeof(Callouts.HospitalEmergency));`

### Creating Callouts
Please refer to the [Callout Template.](https://github.com/YobB1n/YobbinCallouts/wiki/Callout-Template).