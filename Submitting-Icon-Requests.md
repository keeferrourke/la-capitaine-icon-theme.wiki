# Submitting Icon Requests
I'm a busy student and have a lot on my plate in addition to maintaining this icon theme. Following the expected formats for issues makes my life easier and ensures that your request is fulfilled faster.

Please note that I absolutely do not maintain a timeline for icon development, and any deadlines I set are *loose*. You can [throw some money at me](https://krourke.org/contact#donate) if you want your issue to take higher priority.

## Desktop application icons
If you've found an application icon that is unthemed on your desktop, you may either contact me directly or [open an issue](https://github.com/keeferrourke/la-capitaine-icon-theme/issues) on Github that consists of (at minimum) the following information:

 * The name of the affected application
 * The expected name of the icon from the application's *.desktop file
 * The context of the icon (i.e. applications, categories, status, emblems, etc.)
 * An image reference of the original icon

Please title your issue as **[Request] _Name of Application_**.

### Example issue
> **[Request] Draftsight**
>
> Icon name: dassault-systemes.draftsight
> 
> Context: CAD drawing app
> 
> Icon reference: 
> 
> ![draftsight](https://cloud.githubusercontent.com/assets/10538213/20508949/cb19eacc-b02a-11e6-9977-6b301a1d3fc4.png)
> 
> **dassault-systemes_draftsight.desktop content**
> ```
> [Desktop Entry]
> Name=DraftSight
> Comment=Editing CAD images
> GenericName=DraftSight
> Exec="/opt/dassault-systemes/DraftSight/Linux/DraftSight"
> Path=/opt/dassault-systemes/DraftSight/Linux
> Type=Application
> Terminal=false
> Icon=dassault-systemes.draftsight
> MimeType=image/vnd.dwg;image/vnd.dwt;image/vnd.dxf;application-vnd.dassault-systemes.draftsight-dwg;application-vnd.dassault-systemes.draftsight-dwt;application-vnd.dassault-systemes.draftsight-dxf
> Categories=Application;Graphics;2DGraphics;RasterGraphics;
> ```


## Actions, status, and other small or symbolic icons
For action / symbolic-status icons, I consider these issues to be bugs, because they may horribly affect the consistency of a UI. Sometimes the icon is missing, or the SVG+XML is bad and fails to render under some engines. Please submit the following information:

 * The name of the missing or unthemed icon
 * The name of the application that fails to display it properly
 * The name of the desktop environment you use
 * A screenshot of the problematic UI
 * Any additional information that may help diagnose the problem

Please title your issues as: **[Bug] Missing _Icon Description_ in _Affected Application_**

### Example Issue
> **[Bug] Missing save and settings icons in Kate**
> 
> The save and settings icons fail to render in the Kate text editor under KDE.
> 
> Affected icons:
>
> * `actions/22x22/document-save.svg`
> * `actions/22x22/document-preferences.svg`
>
> Annotated Screenshot:
> ![screenshot](https://cloud.githubusercontent.com/assets/1557010/22852697/47ba47aa-f042-11e6-87cb-4bc1f5b45e02.png)
>
> Possible source of the problem:
>
> An SVG rendering error occurred for `actions/22x22/document-save.svg`. Attempting to open the image in Firefox yields the following error:
>
> ```
> XML Parsing Error: prefix not bound to a namespace
> Location: file:///home/user/.icons/la-capitaine-icon-theme/actions/22x22/document-save.svg
> Line Number 11, Column 5:
>     <g
> _____^
> ```
