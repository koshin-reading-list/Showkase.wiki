### Main modules
- showkase
- showkase-annotation
- showkase-processor

#### showkase
render `ShowkaseBrowserComponent` to page.
> known issue: 
> can't render image in [ComponentCard](https://github.com/airbnb/Showkase/blob/65314e628e536e27adc5da9655d4bedac76916f1/showkase/src/main/java/com/airbnb/android/showkase/ui/CommonComponents.kt#L58) 

#### showkase-annotation
defines annotations:
- ShowkaseRoot
- ...

#### showkase-processor
> using room [X-Processing](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:room/room-compiler-processing/) to support kapt and ksp both.



