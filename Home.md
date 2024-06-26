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
Gnd to Blue: not measured yet
Gnd to Blue-White: 
Gnd to Green: 
Gnd to Green-White: 
Gnd to Brown: 
Gnd to Brown-White: 
```


## What's next

Analyzing the signals using a Logic Analyzer:
![image](https://github.com/T-vK/MackieShowboxReverseEngineering/assets/11368523/8d68e145-97ff-494c-8cd8-16dd9ab85e08)

But I only just started and don't know what protocol this is etc yet.

