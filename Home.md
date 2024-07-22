The Mackie Showbox consists of two units:
- The Speaker Box (Mackie also refers to it as the "base" or the "base unit")
- The Mixing Console (Mackie also refers to it as the "breakaway mixer", the "UI", the "Showbox UI", the "remote unit" and the "Performer Remote unit" and simply the "remote")

My source for this is the Showbox updater [ShowBoxUpdater_v1.1.x_Win.zip](https://mackie.com/img/file_resources/ShowBoxUpdater_v1.1.x_Win.zip) which can be found [here](https://mackie.com/de/products/battery-powered/live-sound/showbox.html#downloads-and-resources).

### How to extract the firmware images
#### From firmware update:
<details>
  <summary>Show</summary> 

  - `ShowBoxUpdater_v1.1.x_Win.zip`
    Extract with: 7z or any other zip extraction tool
    Contents:
      ```
      .
      ├── ShowBoxUpdater_v1.1.x.msi
      └── ShowBoxUpdater_v1.1.x_Release_Notes.pdf
      ```
    - `ShowBoxUpdater_v1.1.x.msi`
      Extract with: UniExtraxt
      Contents:
        ```
        .
        ├── [5]DigitalSignature
        ├── [5]MsiDigitalSignatureEx
        ├── [5]SummaryInformation
        ├── !ActionText
        ├── !AdminExecuteSequence
        ├── !AdminUISequence
        ├── !AdvtExecuteSequence
        ├── !Binary
        ├── Binary.aicustact.dll
        ├── Binary.banner.jpg
        ├── Binary.cmdlinkarrow
        ├── Binary.completi
        ├── Binary.custicon
        ├── Binary.exclamic
        ├── Binary.info
        ├── Binary.insticon
        ├── Binary.New
        ├── Binary.performerupdater_dialog.bmp
        ├── Binary.removico
        ├── Binary.repairic
        ├── Binary.tabback
        ├── Binary.Up
        ├── !BootstrapperUISequence
        ├── !CheckBox
        ├── !_Columns
        ├── !Component
        ├── !Control
        ├── !ControlCondition
        ├── !ControlEvent
        ├── !CreateFolder
        ├── !CustomAction
        ├── !Dialog
        ├── !Directory
        ├── disk1.cab
        ├── !Error
        ├── !EventMapping
        ├── !Feature
        ├── !FeatureComponents
        ├── !File
        ├── !Icon
        ├── Icon.showbox.exe
        ├── !InstallExecuteSequence
        ├── !InstallUISequence
        ├── !LaunchCondition
        ├── !Media
        ├── !Property
        ├── !RadioButton
        ├── !Registry
        ├── !Shortcut
        ├── !_StringData
        ├── !_StringPool
        ├── !_Tables
        ├── !TextStyle
        ├── !UIText
        ├── !Upgrade
        └── !_Validation
        ```
      - `disk1.cab`
        Extract with: 7z (UniExtract probably works too)
        Contents:
        ```
        .
        ├── AbstractButton.qml
        ├── ActionGroup.qml
        ├── Action.qml
        ├── ApplicationWindow.qml
        ├── ApplicationWindow.qml_1
        ├── ApplicationWindow.qml_2
        ├── ApplicationWindow.qml_3
        ├── ApplicationWindow.qml_4
        ├── Blend.qml
        ├── blhost.exe
        ├── BoxShadow.qml
        ├── BrightnessContrast.qml
        ├── BusyIndicator.qml
        ├── BusyIndicator.qml_1
        ├── BusyIndicator.qml_2
        ├── BusyIndicator.qml_3
        ├── BusyIndicator.qml_4
        ├── ButtonGroup.qml
        ├── ButtonPanel.qml
        ├── Button.qml
        ├── Button.qml_1
        ├── Button.qml_2
        ├── Button.qml_3
        ├── Button.qml_4
        ├── CheckBox.qml
        ├── CheckBox.qml_1
        ├── CheckBox.qml_2
        ├── CheckBox.qml_3
        ├── CheckBox.qml_4
        ├── CheckDelegate.qml
        ├── CheckDelegate.qml_1
        ├── CheckDelegate.qml_2
        ├── CheckDelegate.qml_3
        ├── CheckDelegate.qml_4
        ├── check_firmware.bat
        ├── CheckIndicator.qml
        ├── CheckIndicator.qml_1
        ├── CheckIndicator.qml_2
        ├── Colorize.qml
        ├── ColorOverlay.qml
        ├── ComboBox.qml
        ├── ComboBox.qml_1
        ├── ComboBox.qml_2
        ├── ComboBox.qml_3
        ├── ComboBox.qml_4
        ├── config_qspiflash.bat
        ├── ConicalGradient.qml
        ├── Container.qml
        ├── Control.qml
        ├── CursorDelegate.qml
        ├── D3Dcompiler_47.dll
        ├── DelayButton.qml
        ├── DelayButton.qml_1
        ├── DelayButton.qml_2
        ├── DelayButton.qml_3
        ├── DelayButton.qml_4
        ├── delete_install_files.bat
        ├── Desaturate.qml
        ├── DialogButtonBox.qml
        ├── DialogButtonBox.qml_1
        ├── DialogButtonBox.qml_2
        ├── DialogButtonBox.qml_3
        ├── DialogButtonBox.qml_4
        ├── Dialog.qml
        ├── Dialog.qml_1
        ├── Dialog.qml_2
        ├── Dialog.qml_3
        ├── Dialog.qml_4
        ├── Dial.qml
        ├── Dial.qml_1
        ├── Dial.qml_2
        ├── Dial.qml_3
        ├── Dial.qml_4
        ├── diff.exe
        ├── DirectionalBlur.qml
        ├── Displace.qml
        ├── Drawer.qml
        ├── Drawer.qml_1
        ├── Drawer.qml_2
        ├── Drawer.qml_3
        ├── Drawer.qml_4
        ├── DropShadowBase.qml
        ├── DropShadowBase.qmlc
        ├── DropShadow.qml
        ├── ElevationEffect.qml
        ├── erase_firmware.bat
        ├── FastBlur.qml
        ├── FastGlow.qml
        ├── FastGlow.qmlc
        ├── FastInnerShadow.qml
        ├── FastInnerShadow.qmlc
        ├── FastMaskedBlur.qml
        ├── FastMaskedBlur.qmlc
        ├── filesize.bat
        ├── firmware_update_base.bat
        ├── firmware_update.bat
        ├── firmware_update_remote.bat
        ├── flashloader_boot_usb.bat
        ├── Frame.qml
        ├── Frame.qml_1
        ├── Frame.qml_2
        ├── Frame.qml_3
        ├── Frame.qml_4
        ├── GammaAdjust.qml
        ├── GaussianBlur.qml
        ├── GaussianDirectionalBlur.qml
        ├── GaussianDirectionalBlur.qmlc
        ├── GaussianGlow.qml
        ├── GaussianGlow.qmlc
        ├── GaussianInnerShadow.qml
        ├── GaussianInnerShadow.qmlc
        ├── GaussianMaskedBlur.qml
        ├── GaussianMaskedBlur.qmlc
        ├── get_firmware_file_size.bat
        ├── Glow.qml
        ├── GroupBox.qml
        ├── GroupBox.qml_1
        ├── GroupBox.qml_2
        ├── GroupBox.qml_3
        ├── GroupBox.qml_4
        ├── HorizontalHeaderView.qml
        ├── HorizontalHeaderView.qml_1
        ├── HorizontalHeaderView.qml_2
        ├── HorizontalHeaderView.qml_3
        ├── HorizontalHeaderView.qml_4
        ├── HueSaturation.qml
        ├── InnerShadow.qml
        ├── ItemDelegate.qml
        ├── ItemDelegate.qml_1
        ├── ItemDelegate.qml_2
        ├── ItemDelegate.qml_3
        ├── ItemDelegate.qml_4
        ├── ivt_flashloader.bin
        ├── ivt_performer_dcd_unsigned_nopadding.bin
        ├── ivt_performer_ui_extracted_unsigned_nopadding.bin
        ├── Label.qml
        ├── Label.qml_1
        ├── Label.qml_2
        ├── Label.qml_3
        ├── Label.qml_4
        ├── LevelAdjust.qml
        ├── libEGL.dll
        ├── libGLESv2.dll
        ├── LinearGradient.qml
        ├── list_ports.ps1
        ├── MaskedBlur.qml
        ├── MenuBarItem.qml
        ├── MenuBarItem.qml_1
        ├── MenuBarItem.qml_2
        ├── MenuBarItem.qml_3
        ├── MenuBar.qml
        ├── MenuBar.qml_1
        ├── MenuBar.qml_2
        ├── MenuBar.qml_3
        ├── MenuItem.qml
        ├── MenuItem.qml_1
        ├── MenuItem.qml_2
        ├── MenuItem.qml_3
        ├── MenuItem.qml_4
        ├── Menu.qml
        ├── Menu.qml_1
        ├── Menu.qml_2
        ├── Menu.qml_3
        ├── Menu.qml_4
        ├── MenuSeparator.qml
        ├── MenuSeparator.qml_1
        ├── MenuSeparator.qml_2
        ├── MenuSeparator.qml_3
        ├── MenuSeparator.qml_4
        ├── modelsplugin.dll
        ├── OpacityMask.qml
        ├── opengl32sw.dll
        ├── PageIndicator.qml
        ├── PageIndicator.qml_1
        ├── PageIndicator.qml_2
        ├── PageIndicator.qml_3
        ├── PageIndicator.qml_4
        ├── Page.qml
        ├── Page.qml_1
        ├── Page.qml_2
        ├── Page.qml_3
        ├── Page.qml_4
        ├── Pane.qml
        ├── Pane.qml_1
        ├── Pane.qml_2
        ├── Pane.qml_3
        ├── Pane.qml_4
        ├── plugins.qmltypes
        ├── plugins.qmltypes_1
        ├── plugins.qmltypes_10
        ├── plugins.qmltypes_11
        ├── plugins.qmltypes_12
        ├── plugins.qmltypes_13
        ├── plugins.qmltypes_14
        ├── plugins.qmltypes_2
        ├── plugins.qmltypes_3
        ├── plugins.qmltypes_4
        ├── plugins.qmltypes_5
        ├── plugins.qmltypes_6
        ├── plugins.qmltypes_7
        ├── plugins.qmltypes_8
        ├── plugins.qmltypes_9
        ├── Popup.qml
        ├── Popup.qml_1
        ├── Popup.qml_2
        ├── Popup.qml_3
        ├── Popup.qml_4
        ├── ProgressBar.qml
        ├── ProgressBar.qml_1
        ├── ProgressBar.qml_2
        ├── ProgressBar.qml_3
        ├── ProgressBar.qml_4
        ├── qgenericbearer.dll
        ├── qgif.dll
        ├── qicns.dll
        ├── qico.dll
        ├── qjpeg.dll
        ├── qmldbg_debugger.dll
        ├── qmldbg_inspector.dll
        ├── qmldbg_local.dll
        ├── qmldbg_messages.dll
        ├── qmldbg_nativedebugger.dll
        ├── qmldbg_native.dll
        ├── qmldbg_preview.dll
        ├── qmldbg_profiler.dll
        ├── qmldbg_quickprofiler.dll
        ├── qmldbg_server.dll
        ├── qmldbg_tcp.dll
        ├── qmldir
        ├── qmldir_1
        ├── qmldir_10
        ├── qmldir_11
        ├── qmldir_12
        ├── qmldir_13
        ├── qmldir_14
        ├── qmldir_15
        ├── qmldir_2
        ├── qmldir_3
        ├── qmldir_4
        ├── qmldir_5
        ├── qmldir_6
        ├── qmldir_7
        ├── qmldir_8
        ├── qmldir_9
        ├── qmlplugin.dll
        ├── qqc2materialstyleplugin.dll
        ├── qquicklayoutsplugin.dll
        ├── qsgd3d12backend.dll
        ├── qsvg.dll
        ├── qsvgicon.dll
        ├── Qt5Core.dll
        ├── Qt5Gui.dll
        ├── Qt5Network.dll
        ├── Qt5Qml.dll
        ├── Qt5QmlModels.dll
        ├── Qt5QmlWorkerScript.dll
        ├── Qt5QuickControls2.dll
        ├── Qt5Quick.dll
        ├── Qt5QuickTemplates2.dll
        ├── Qt5RemoteObjects.dll
        ├── Qt5Svg.dll
        ├── Qt5Widgets.dll
        ├── qt_ar.qm
        ├── qt_bg.qm
        ├── qt_ca.qm
        ├── qt_cs.qm
        ├── qt_da.qm
        ├── qt_de.qm
        ├── qt_en.qm
        ├── qt_es.qm
        ├── qt_fa.qm
        ├── qt_fi.qm
        ├── qt_fr.qm
        ├── qtga.dll
        ├── qt_gd.qm
        ├── qtgraphicaleffectsplugin.dll
        ├── qtgraphicaleffectsprivate.dll
        ├── qt_he.qm
        ├── qt_hr.qm
        ├── qt_hu.qm
        ├── qtiff.dll
        ├── qt_it.qm
        ├── qt_ja.qm
        ├── qt_ko.qm
        ├── qt_lv.qm
        ├── qt_nl.qm
        ├── qt_nn.qm
        ├── qt_pl.qm
        ├── qt_pt_BR.qm
        ├── qtqmlremoteobjects.dll
        ├── qtqmlstatemachine.dll
        ├── qtquick2plugin.dll
        ├── qtquickcontrols2fusionstyleplugin.dll
        ├── qtquickcontrols2imaginestyleplugin.dll
        ├── qtquickcontrols2plugin.dll
        ├── qtquickcontrols2universalstyleplugin.dll
        ├── qtquicktemplates2plugin.dll
        ├── qt_ru.qm
        ├── qt_sk.qm
        ├── qt_tr.qm
        ├── qt_uk.qm
        ├── qtvirtualkeyboard_hangul.dll
        ├── qtvirtualkeyboard_openwnn.dll
        ├── qtvirtualkeyboard_pinyin.dll
        ├── qtvirtualkeyboardplugin.dll
        ├── qtvirtualkeyboard_tcime.dll
        ├── qtvirtualkeyboard_thai.dll
        ├── qt_zh_CN.qm
        ├── qt_zh_TW.qm
        ├── qwbmp.dll
        ├── qwebp.dll
        ├── qwindows.dll
        ├── qwindowsvistastyle.dll
        ├── RadialBlur.qml
        ├── RadialGradient.qml
        ├── RadioButton.qml
        ├── RadioButton.qml_1
        ├── RadioButton.qml_2
        ├── RadioButton.qml_3
        ├── RadioButton.qml_4
        ├── RadioDelegate.qml
        ├── RadioDelegate.qml_1
        ├── RadioDelegate.qml_2
        ├── RadioDelegate.qml_3
        ├── RadioDelegate.qml_4
        ├── RadioIndicator.qml
        ├── RadioIndicator.qml_1
        ├── RadioIndicator.qml_2
        ├── RangeSlider.qml
        ├── RangeSlider.qml_1
        ├── RangeSlider.qml_2
        ├── RangeSlider.qml_3
        ├── RangeSlider.qml_4
        ├── RectangularGlow.qml
        ├── RectangularGlow.qml_1
        ├── RecursiveBlur.qml
        ├── RoundButton.qml
        ├── RoundButton.qml_1
        ├── RoundButton.qml_2
        ├── RoundButton.qml_3
        ├── RoundButton.qml_4
        ├── ScrollBar.qml
        ├── ScrollBar.qml_1
        ├── ScrollBar.qml_2
        ├── ScrollBar.qml_3
        ├── ScrollBar.qml_4
        ├── ScrollIndicator.qml
        ├── ScrollIndicator.qml_1
        ├── ScrollIndicator.qml_2
        ├── ScrollIndicator.qml_3
        ├── ScrollIndicator.qml_4
        ├── ScrollView.qml
        ├── sdphost.exe
        ├── set_date_time.ps1
        ├── ShowBoxUpdater.exe
        ├── show_performer_com_port.ps1
        ├── SliderGroove.qml
        ├── SliderHandle.qml
        ├── SliderHandle.qml_1
        ├── Slider.qml
        ├── Slider.qml_1
        ├── Slider.qml_2
        ├── Slider.qml_3
        ├── Slider.qml_4
        ├── SpinBox.qml
        ├── SpinBox.qml_1
        ├── SpinBox.qml_2
        ├── SpinBox.qml_3
        ├── SpinBox.qml_4
        ├── SplitView.qml
        ├── SplitView.qml_1
        ├── SplitView.qml_2
        ├── SplitView.qml_3
        ├── SplitView.qml_4
        ├── StackView.qml
        ├── StackView.qml_1
        ├── StackView.qml_2
        ├── StackView.qml_3
        ├── SwipeDelegate.qml
        ├── SwipeDelegate.qml_1
        ├── SwipeDelegate.qml_2
        ├── SwipeDelegate.qml_3
        ├── SwipeDelegate.qml_4
        ├── SwipeView.qml
        ├── SwipeView.qml_1
        ├── SwipeView.qml_2
        ├── SwitchDelegate.qml
        ├── SwitchDelegate.qml_1
        ├── SwitchDelegate.qml_2
        ├── SwitchDelegate.qml_3
        ├── SwitchDelegate.qml_4
        ├── SwitchIndicator.qml
        ├── SwitchIndicator.qml_1
        ├── SwitchIndicator.qml_2
        ├── Switch.qml
        ├── Switch.qml_1
        ├── Switch.qml_2
        ├── Switch.qml_3
        ├── Switch.qml_4
        ├── TabBar.qml
        ├── TabBar.qml_1
        ├── TabBar.qml_2
        ├── TabBar.qml_3
        ├── TabBar.qml_4
        ├── TabButton.qml
        ├── TabButton.qml_1
        ├── TabButton.qml_2
        ├── TabButton.qml_3
        ├── TabButton.qml_4
        ├── TextArea.qml
        ├── TextArea.qml_1
        ├── TextArea.qml_2
        ├── TextArea.qml_3
        ├── TextArea.qml_4
        ├── TextField.qml
        ├── TextField.qml_1
        ├── TextField.qml_2
        ├── TextField.qml_3
        ├── TextField.qml_4
        ├── ThresholdMask.qml
        ├── ToolBar.qml
        ├── ToolBar.qml_1
        ├── ToolBar.qml_2
        ├── ToolBar.qml_3
        ├── ToolBar.qml_4
        ├── ToolButton.qml
        ├── ToolButton.qml_1
        ├── ToolButton.qml_2
        ├── ToolButton.qml_3
        ├── ToolButton.qml_4
        ├── ToolSeparator.qml
        ├── ToolSeparator.qml_1
        ├── ToolSeparator.qml_2
        ├── ToolSeparator.qml_3
        ├── ToolSeparator.qml_4
        ├── ToolTip.qml
        ├── ToolTip.qml_1
        ├── ToolTip.qml_2
        ├── ToolTip.qml_3
        ├── ToolTip.qml_4
        ├── Tumbler.qml
        ├── Tumbler.qml_1
        ├── Tumbler.qml_2
        ├── Tumbler.qml_3
        ├── Tumbler.qml_4
        ├── unsigned_MIMXRT1010_flashloader_nopadding.bin
        ├── VerticalHeaderView.qml
        ├── VerticalHeaderView.qml_1
        ├── VerticalHeaderView.qml_2
        ├── VerticalHeaderView.qml_3
        ├── VerticalHeaderView.qml_4
        ├── windowplugin.dll
        ├── workerscriptplugin.dll
        ├── write_fcb.bat
        ├── write_firmware.bat
        └── ZoomBlur.qml
        ```
      - Firmware
        The firmware consists of multiple images:
          - ivt_performer_ui_extracted_unsigned_nopadding.bin
          - ivt_performer_dcd_unsigned_nopadding.bin
          - ivt_flashloader.bin
          - unsigned_MIMXRT1010_flashloader_nopadding.bin
</details>

#### From the hardware
Not tested yet, but on the PCB of the breakaway mixer, next to the MIMXRT1010, there is an SPI flash chip, which is most likely holding the firmware. 

![IMG_20240622_174416-with-description](https://github.com/T-vK/MackieShowboxReverseEngineering/assets/11368523/6d9a3df3-54e9-4fae-9559-8f8d8d00f6b8)

I think it would be possible to extract and flash it using a [cheap USB programmer](https://www.aliexpress.com/item/32300047786.html). FOr the base unit it'S progrably similar, but I haven't taken it appart yet.

### The firmware
`ivt_performer_ui_extracted_unsigned_nopadding.bin` appears to be the application firmware image for the breakaway mixer.  
`ivt_performer_dcd_unsigned_nopadding.bin` appears to be the application firmware image for the speaker box (base unit).
`ivt_flashloader.bin` I am guessing is the flashloader firmware image for the base unit.
`unsigned_MIMXRT1010_flashloader_nopadding.bin` I am guessing is the flashloader firmware image for the breakaway mixer (at least I know the breakaway mixer uses a MIMXRT1010.

#### Firmware analysis
You can use [Ghidra](https://ghidra-sre.org/) with these settings:
![image](https://github.com/T-vK/MackieShowboxReverseEngineering/assets/11368523/bc5ffb69-c02e-447f-a6a8-0f6908fac90f)


## Wireing

### External connections (RJ-45 and pogo pins)
All connections checked while the system was powered off and while the breakaway mixer was completely disconnected from the base unit.  
Tool used: continuity tester

#### Mixing Console
```
Mixing Console RJ-45:
Cat5 Shield to Pin 4 (mixer), Pin 7 (mixer), USB Shield (mixer), USB Gnd (mixer), Orange-White, Orange
Orange-White to Pin 4 (mixer), Pin 7 (mixer), USB Shield, USB Gnd (mixer), Orange, Cat5 Shield
Orange to Pin 4 (mixer), Pin 7 (mixer), USB Shield (mixer), USB Gnd (mixer), Cat5 Shield, Orange-White
Blue-White to Pin 3
Blue to Pin 5
Green-White to Pin 6
Green to Pin 2
Brown-White to Brown
Brown to Brown-White

Mixing Console Pins:
Pin 1 to 
Pin 2 to Green
Pin 3 to Blue-White
Pin 4 to Pin 7 (mixer), Cat5 Shield, USB Shield (mixer), USB Gnd (mixer)
Pin 5 to Blue
Pin 6 to Green-White
Pin 7 to Pin 4 (mixer), Cat5 Shield, USB Shield (mixer), USB Gnd (mixer)

Mixing Console USB:
Shield to Pin 4 (mixer), Pin 7 (mixer), Cat5 Shield, Orange, Orange-White
VCC to ---
Gnd to Pin 4 (mixer), Pin 7 (mixer), Cat5 Shield, Orange, Orange-White
D+ to ---
D- to ---
```


#### Base Unit
```
Base Unit RJ-45:
Cat5 Shield to Pin 7 (base), Orange-White, Orange
Orange-White to Pin 7 (base), Cat5 Shield, Orange
Orange to Pin 7 (base), Cat5 Shield, Orange-White
Green-White to Pin 6 (base)
Blue to Pin 5 (base)
Blue-White to Pin 3 (base), Pin 7 (base), Cat5 Shield, Orange, Orange-White, Brown, Brown-White
Green to Pin 2 (base)
Brown-White to Pin 7 (base), Cat5 Shield, Orange, Orange-White, Brown
Brown to Pin 7 (base), Cat5 Shield, Orange, Orange-White, Brown-White

Base Unit Pins:
Pin 1 to ---
Pin 2 to Green
Pin 3 to Pin 7 (base), Cat5 Shield, Orange, Orange-White, Green-White, Brown, Brown-White, USB Gnd, USB Shield
Pin 4 to ---
Pin 5 to Blue
Pin 6 to Green-White
Pin 7 to Cat5 Shield, Orange, Orange-White

Base Unit USB:
Shield to Pin 7 (base)
VCC to ---
Gnd to Pin 7 (base)
D+ to ---
D- to ---
```

### Voltages

#### Mixing Console (Measured while connected via RJ-45)
```
Mixing Console Pins:
Gnd to Pin 1: 11.4V
Gnd to Pin 2: 3.27V
Gnd to Pin 3: 3.27
Gnd to Pin 4: 0V
Gnd to Pin 5: 3.3V
Gnd to Pin 6: 3.3V

Mixing Console RJ-45
Gnd to Orange: 0V
Gnd to Orange-White: 0V
Gnd to Blue: 3.30V
Gnd to Blue-White: 3.26V
Gnd to Green: 3.26V
Gnd to Green-White: 3.30V 
Gnd to Brown: 11.84V
Gnd to Brown-White: 11.84V
```


## Analyzing the signals using a Logic Analyzer and PipeView:
A simple but totally sufficient USB Logic Analyzer with 8 channels can be found on ebay and aliexpres for less than 5 bucks.  
And you also need to get two RJ-45 breakout boards or a proper PCB for the purpose of exposing the cat5 wires while the cat5 cable is connected to both the base unit and the breakaway mixer. (Or remove the shielding and isolation of a cat5 cable that you are willing to sacrifice.)

Since Orange and Orange-White are effectively Gnd and Brown as well as Brown-White are clearly carrying a supply voltage rather than data, I only connected Green, Blue, Green-White and Blue-White to the Logic Analyzer. 

As you can see from the screenshot, only Channel 0 (my green wire) and Channel 1 (my blue wire) are showing any data. Channel 3+4 (Green-White and Blue-white) always stay high.
So we are left with two data lanes. This means we can rule out a sh*t ton of possible protocols. The most likely ones left are I²C and UART. But clearly there is no clock signal, so this leaves only UART. Now let's look at the length of the shortest low we can find and see if we can match it to a common baud rate... 115200 matches perfectly. 

![image](https://github.com/T-vK/MackieShowboxReverseEngineering/assets/11368523/8d68e145-97ff-494c-8cd8-16dd9ab85e08)

## Analyzing the UART data
If you looked closely, you have already noticed that every packet starts with bytes 0xBE 0xEF and every packet ends with 0xEF 0xBE.

Let's ditch the logic analyzer and move to USB TTL adapters (> 5 bucks on ebay and aliexpress). Make sure it supports 3.3v and is configured accordingly if necessary. You will need two of them.

Now let's write a simple python script to identify the packets and log them to a console. For now let's only use one serial adapter and log the green wire:

``` python
import serial

# Define the markers
START_MARKER = bytes([0xBE, 0xEF])
END_MARKER = bytes([0xEF, 0xBE])

# Open serial port
ser = serial.Serial('/dev/ttyUSB0', baudrate=115200)

# Buffer to store received bytes
buffer = bytearray()

while True:
    # Read one byte from serial port
    byte = ser.read()
    
    # Append byte to buffer
    buffer.append(byte[0])
    
    # Check if buffer contains start and end markers
    if buffer[-len(END_MARKER):] == END_MARKER:
        start_idx = buffer.find(START_MARKER)
        if start_idx != -1:
            # Extract the packet (excluding markers)
            packet = buffer[start_idx+len(START_MARKER):-len(END_MARKER)]
            
            # Print packet in hexadecimal format
            print('Packet:', packet.hex())
            
            # Remove processed bytes from buffer
            del buffer[:start_idx+len(START_MARKER)+len(packet)+len(END_MARKER)]

# Close serial port
ser.close()
```

Here is a some of my output:

```
Packet: 010100ff
Packet: 00ff00
Packet: 010100ff
Packet: 010100ff
Packet: 0503005900000001
Packet: 00ff00
Packet: 00ff00
Packet: 010100ff
Packet: 0503005900000000
Packet: 00ff00
Packet: 00ff00
```


`0503005900000001` is always sent when I mute the showbox using the mute button.  
And `0503005900000000` is always sent when I unmute the showbox the the same button.

So we already managed to successfully hack into the system and read the mute state.  
Now there are two things left to do: 

1. Figure out what all the other packets do that are contently sent even when you don't do anything at all.  
2. Figure out which button/command corresponds to which data packet.

I'm 90% done with it now. All the important packets have been deciphered. I went ahead and created an ESP/Arduino library: https://github.com/T-vK/ShowboxInterceptor

Now you can use your ESP32 to programmatically change settings, trigger action or read the state of anything you want. 

I have already written a prrof of concept for controlling the looper using two buttons instead of just one. This way we get reduced latency and can have a separate stop button that doesn't need to be pressed twice to trigger a stop.

I've also written a proof of concept for a preset switcher, allowing you to assign snapshots to footswitches.

And I'm currently writing a proof of concept for a booster pedal which tells the Showbox to raise the volume of your guitar when you press it (for solos etc. Could also set the fx to distortion).

# The future
There is immense potential in making the Mackie Showbox (which in itself is already completely unmatched) even more powerful. 

Things we could write/do now:

- Get more granular control over volume/gain/compressor/eq etc
- Unlimited amounts of presets (E.g. one preset per song) stored on the ESP32 instead of the Showbox
- Turn on/off the built-in tuner with a footswitch
- Add support for Xsonic Airstep Smart Controller and similar devices
- Add MIDI support (BLE MIDI, RTP-MIDI (MIDI over Wifi/Ethernet), USB MIDI, standard MIDI)
- Add unlimited amounts of footswitches etc
- Control the Showbox from a tablet via BLE MIDI app
- Control the Showbox from a web browser via Wifi or Ethernet
- Read the battery percentage and show it on your phone
- Turn the breakaway mixer into a DAW Controller
- Control the Showbox using a DAW controller
- We could also utilize the ESP32 to simultaniously act as a page turner for your tablet
- Exposing the 12V lines to power devices would also be an option
- Exposing more than 1 USB charging port would also work
- Or how about adding another step down converter to allow directly powering your 9V devices from the Showbox?
...

# Can we make it pretty?
For now my prototype looks like this:
![image](https://github.com/user-attachments/assets/cf8d6147-c852-4768-bbd8-cdc0552f270a)

Not particularly pretty and not really fit for such a minimalist product. I'm hoping to create a 3D model for a box that perfectly fits into the gap of the Showbox where the breakaway mixer usually goes. This way, the setup will look less cluttered when performing.