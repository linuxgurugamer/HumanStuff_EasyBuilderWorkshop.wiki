# **This pack is designed for use with these 100% FREE tools**:

### I can match 95% of tools, listed below, with free online &quot;software as a service&quot; alternatives.

***

## **WINDOWS 8.1:**   ![](RackMultipart20201007-4-d7hlgx_html_7c195ee86d0694d6.gif) [here](https://www.microsoft.com/en-us/software-download/windows8ISO)URL: [https://www.microsoft.com/en-us/software-download/windows8ISO](https://www.microsoft.com/en-us/software-download/windows8ISO) 

* NOT FREE, BUT 98% CHANCE YOU OWN A LEGAL &quot;KEY&quot; FROM THE PC YOU ARE USING RIGHT NOW TO PLAY KSP

![](RackMultipart20201007-4-d7hlgx_html_7c195ee86d0694d6.gif) **I know &quot;** _ **What do I mean?** _ **&quot;****.. it can do anything Win10 can (with MINOR tweaking) &amp; uses the least system resources of a 64bit Windows OS other than XP Pro64. Uses same drivers as windows 10.  ****Last &quot;no MS-spyware mega bundle&quot; Windows too**![](RackMultipart20201007-4-d7hlgx_html_7c195ee86d0694d6.gif)
  _**Your win7 upgrade, also a win8 &amp; win10 coa (&quot;licence key&quot;) or OTHER &quot;upgrade&quot; to Win10 is allowed for Windows 8.1 activation**_ **:** [see here](https://download.microsoft.com/download/6/8/9/68964284-864d-4a6d-aed9-f2c1f8f23e14/downgrade_rights.pdf)

## **Paint.net:****   **_** GIMP has nothing on Paint.net NOW in v4.x,**_ This thing could be a 1 stop shop for 8 bit per channel work, all the way to mipmaps and encoding to DXT1 to DXT5, BC1, BC1a, BC3, BC3nm, BC6H\_SF, BC6H\_UF &amp; BC7, UNORM, sRGB &amp; Typeless

* **Gimps GIMP, like its a gimp!**  As a free raster editor due to &quot;xfc&quot;. _XFC is NOT a real image format!_ I wont go into it. It handles EVERYTHING 8 bit per channel and has &quot;a enhanced version&quot; &amp; massive plugins library. **HANDLES ANY 8 BIT PER CHANNEL FORMAT! OPTIMIZED! ENCODES TO dds, GENERATES MIPMAPS, HAS &quot;every tool under the sun plus&quot; FOR 8bpc**

## **Kirita** : [here](https://krita.org/en/download/krita-desktop/) **DO NOT DOWNLOAD FROM MS STORE OR STEAM, DEV WEBSITE ONLY ** URL: [https://krita.org/en/download/krita-desktop/](https://krita.org/en/download/krita-desktop/)

* **BOW BEFORE ZO.... umm,** _ **The worlds greatest free raster image editor.** Handles 16 pit per channel. Paint.net has better plugins/features. **Handles EXR, ORA and other 16 bit per channel formats**

##  **Nvidia Stand Alone Texture Tool GUI** :[here](https://developer.nvidia.com/nvidia-texture-tools-exporter) URL: [https://developer.nvidia.com/nvidia-texture-tools-exporter](https://developer.nvidia.com/nvidia-texture-tools-exporter)

* THE BEST GUI DXT/BC ENCODER, HANDS DOWN! Easy, has a display, **QUALITY IS AWESOME!**

## **MS Texcon GUI &amp; Command Line tool** : _ **GUI** _ [here](https://vvvv.org/contribution/texconvgui)URL: [https://vvvv.org/contribution/texconvgui](https://vvvv.org/contribution/texconvgui)

* The **MOST up to date** DDS/DXT/BC encoder there is. I will explain its use in EASY DETAILS!  **MORE UP TO DATE, WITH: ** _ **Better Speed ** _ **AND ** _ **Quality than the, so called, almighty CRUNCH! Uses about 1mb less ram to boot!** _

_ **For the &quot;CMD TOOL&quot;:** _

  **Just download texconv from** [**https://github.com/Microsoft/DirectXTex/releases**](https://github.com/Microsoft/DirectXTex/releases) ** SEE SUPER INFO SPOILED!**

Spoiler

**Stick it in the root of the directory you&#39;re going to be running it from,** _**or if you intend to use it a lot stick it in windows\system32.
 The file-name parameter indicates the file(s) to convert using dds, tga, hdr, ppm, pfm, or a WIC-supported format (bmp, jpg, png, jxr, etc.).**_
_**\*Support for OpenEXR (EXR) can be added to the texconv utility. Uncomment #define USE\_OPENEXR in the source, and add the DirectXTex auxiliary module to the project. See Adding OpenEXR for more details including building the OpenEXR library. This adds exr as an option for -ft.**_

AS COMMAND FOR **&quot;BC3\_UNORM: Img\_2\_BC3.bat&quot;, YOU CAN MAKE IN NOTEPAD++ (or even ms-notepad), JUST COPY/PAST BELOW &amp; SAVE AS A &quot;.bat&quot;, ADD AS CONTEXT SHORTCUT TO &quot;**[**cmder**](https://cmder.net/)**&quot; AND RUN FRON A MOUSE CLICK, I HAVE 16 &quot;FAST CMD&#39;S&quot; (MIPMAP &amp; NOT: BC7, BC6H\_SF16, BC6H\_UF16, BC1, BC3, A8, L8, ALL &quot;NON-sRGB&quot;)**

**\*\*** This will go through the **correct &quot;NAMED DXT TYPE&quot; directory,** &amp; all its subdirectories,  MAKE SURE TOO Make a backup, encoding all **\*.\* (ALL supported image formats**) into the BC3 format (adding FULL levels chain of mipmaps), Outputs to the  **correct &quot;NAMED DXT TYPE&quot; directory**
[_ **see here.** _](https://en.wikibooks.org/wiki/Windows_Batch_Scripting)_**for batch sripting how too

 FOR BC3: PLUS USE THE &quot;DXGI\_FORMAT&quot; name minus the &quot;DXGI\_FORMAT&quot; part,**_
  [_ **see here** _](https://docs.microsoft.com/en-us/windows/win32/api/dxgiformat/ne-dxgiformat-dxgi_format?redirectedfrom=MSDN)_**, so change BC3\_UNORM to BC7\_UNORM for BC7, BC6H\_SF16 (HDR), BC6H\_UF16 (non-HDR) , BC1\_UNORM for DXT1, BC1 and BC3 have &quot;UNORM\_SRGB&quot; also for sRGB (without its &quot;Linear&quot;)
 Run it from where you will do conversion,

 THIS IS THE COMMAND **_ _**  **_

Configurable Variables:

**@FORMAT=** BC3\_UNORM (or whatever)

- **This variable is the DDS format, you can change it to any of the following formats:**

**You can double click a format to select the whole thing, and copy it directly, since they&#39;re separated by spaces.**

RGBA BGRA DXT1 DXT2 DXT3 DXT4 DXT5 BC6H\_UF16 BC6H\_SF16 BC7\_UNORM BC7\_UNORM\_SRGB

 R32G32B32A32\_FLOAT R32G32B32A32\_UINT R32G32B32A32\_SINT R32G32B32\_FLOAT R32G32B32\_UINT R32G32B32\_SINT R16G16B16A16\_FLOAT R16G16B16A16\_UNORM R16G16B16A16\_UINT R16G16B16A16\_SNORM R16G16B16A16\_SINT R32G32\_FLOAT R32G32\_UINT R32G32\_SINT R10G10B10A2\_UNORM R10G10B10A2\_UINT R11G11B10\_FLOAT R8G8B8A8\_UNORM R8G8B8A8\_UNORM\_SRGB R8G8B8A8\_UINT R8G8B8A8\_SNORM R8G8B8A8\_SINT R16G16\_FLOAT R16G16\_UNORM R16G16\_UINT R16G16\_SNORM R16G16\_SINT R32\_FLOAT R32\_UINT R32\_SINT R8G8\_UNORM R8G8\_UINT R8G8\_SNORM R8G8\_SINT R16\_FLOAT R16\_UNORM R16\_UINT R16\_SNORM R16\_SINT R8\_UNORM R8\_UINT R8\_SNORM R8\_SINT A8\_UNORM R9G9B9E5\_SHAREDEXP R8G8\_B8G8\_UNORM G8R8\_G8B8\_UNORM BC1\_UNORM BC1\_UNORM\_SRGB BC2\_UNORM BC2\_UNORM\_SRGB BC3\_UNORM BC3\_UNORM\_SRGB BC4\_UNORM BC4\_SNORM BC5\_UNORM BC5\_SNORM B5G6R5\_UNORM B5G5R5A1\_UNORM B8G8R8A8\_UNORM B8G8R8X8\_UNORM R10G10B10\_XR\_BIAS\_A2\_UNORM B8G8R8A8\_UNORM\_SRGB B8G8R8X8\_UNORM\_SRGB

 AYUV Y410 Y416 YUY2 Y210 Y216 B4G4R4A4\_UNORM FP16 FP32 BPTC BPTC\_FLOAT

- DXT5 _Has compression artifacts,_ BGRA is basically uncompressed, BC7 is the recommended format to use for Skyrim, fallout 4, Dirt, LOL, DOTA and many other &quot;recent titles&quot;

**@FINPUT=** InputImages\*

- This variable is the input folder, you can change it to a full direct path like F:\Modding\My Custom Images\* **just don&#39;t use quotes and make sure to have the \* at the end or the script wont work**

**@FOUTPUT=** OutputImages\

- This variable is the same as above but it&#39;s the output folder where the DDS images will be created.

_ **....................................................................................................................................................................................................................................................................................................................................................** _

_ **\* Direct3D can only create BC resources where the top-level width &amp; height are multiples of 4:-** _

_ **-fixbc4x4 ensures this, ** _

**-pow2: Fits each texture to a power-of-2 for width &amp; height, minimizing changes to the aspect ratio. The maximum size for a dimension is based on the -fl switch (defaults to 16384x16384).**

_ **-bc flags: Sets options for BC compression. The flags is a combination of one or more of the following: ** _

- _**u: to use uniform weighting rather than perceptual (BC1-BC3) **_
- _**d: use dithering (BC1-BC3)**_
- _**q: Uses minimal compression (BC7: uses just mode 6) x: Uses maximum compression (BC7: enables mode 0 &amp; 2 usage)**_

_ **-tonemap: Applies tonemap operator based on maximum luminosity to ensure HDR image data is adjusted to an LDR range, ** _

_**-xlum: DDS files with L8, A8L8, or L16 formats are expanded to 8:8:8:8 or 16:16:16:16. Without this flag, they are converted to 1-channel (red) or 2-channel (red/green) formats.**_

_ **-wiclossless: Enable lossless encoding when encoding WIC images. Applies to jpg, tiff, and jxr, ** _

_ **-sepalpha: Separates alpha channel for resize/mipmap generation. This implies an alpha mode setting of DDS\_ALPHA\_MODE\_CUSTOM as this is typically only used if the alpha channel doesn&#39;t contain transparency information.** _

**-pmalpha: Converts the final texture data to use premultiplied alpha. This sets an alpha mode of DDS\_ALPHA\_MODE\_PREMULTIPLIED unless the entire alpha channel is fully opaque.**

**-alpha: Converts a premultiplied alpha image to non-premultiplied alpha (a.k.a. straight alpha).**

**-nogpu= VERY SLOW MODE** (_ **BUT BEST QUALITY** _),

-vflip = Perform VERTICAL flip of image (IF NEEDED),

- **nologo = Suppress copyright message. **

**-wicq number: Provides an image quality setting to use when encoding WIC images ranging from 0.0 to 1.0. Applies to jpg, tiff, and jxr.**

**MIPMAPS: Why to 1 to 16, avg 4 &quot;levels&quot;?****.. the &quot;smallest&quot; mipmap allowed is 4x4, each &quot;level&quot; of mipmap is &quot;half (/2 @ POT) level over it (main image is &quot;level 0&quot;) so each 1024x1024, could have MAX, 8 levels of mipmaps (@ 16K 128 levels, theoretical).  **_** IMHO **_** , 512x512 is as &quot;small&quot; as you need, **** 1 @ 1K , 2 @ 2K, 4 @ 4K, 8 @ 8K &amp; 16 @ 16K**

_ **THE WORK! aka &quot;TexConv\_IMG\_2\_BC3\_UNORM\_MIPMAPED.bat&quot;** _

`**ECHO OFF**`

`**Setlocal EnableDelayedExpansion**`

`**::Variables**`

`**SET @FORMAT=BC3\_UNORM**`

`**SET @InputFolder=%~dp0Input\_IMG\_TO\_BC3\**`

`**SET @OutputFolder=%~dp0Output\_DXT5\_BC3\**`

`**SET @TEXCONVEXE=%~dp0texconv.exe**`

`**SET @TEXCONVEXE02=%~dp0texconv.exe**`

`**:: Check for texconv.exe**`

`**IF EXIST &quot;%@TEXCONVEXE%&quot; SET @TEXCONVEXE=1**`

`**IF &quot;%@TEXCONVEXE%&quot;==&quot;1&quot; GOTO EXESTATE\_1**`

`**:EXESTATE\_0**`

`**TITLE - ERROR! texconv.exe not found!!!**`

`**COLOR 04**`

`**ECHO: &amp;&amp; ECHO: &amp;&amp; ECHO:**`

`**ECHO === ERROR! texconv.exe not found!===**`

`**ECHO:**`

`**ECHO Install Path: &quot;%~dp0texconv.exe&quot;**`

`**ECHO:**`

`**ECHO The script needs texconv.exe in order to work properly.**`

`**ECHO:**`

`**ECHO Please make sure texconv.exe is in: &quot;%~dp0&quot;**`

`**ECHO: &amp;&amp; ECHO:**`

`**GOTO CONT01**`

`**:EXESTATE\_1**`

`**TITLE - Texconv.exe found!!!**`

`**COLOR 0A**`

`**ECHO: &amp;&amp; ECHO: &amp;&amp; ECHO:**`

`**ECHO [texconv.exe Is Installed!]**`

`**ECHO:**`

`**ECHO &quot;%~dp0texconv.exe&quot;**`

`**ECHO:**`

`**GOTO CONT00**`

`**:CONT01**`

`**ECHO: &amp;&amp; ECHO:**`

`**ECHO Please copy/move the missing texconv.exe executable to where the script needs it to be and refresh this window.**`

`**ECHO:**`

`**:CONT00**`

`**IF &quot;%@TEXCONVEXE%&quot;==&quot;1&quot; GOTO START**`

`**ECHO: &amp;&amp; ECHO: &amp;&amp; ECHO [Press any key to refresh the window] &amp;&amp; PAUSE\&gt;NUL**`

`**GOTO SetTexConvPath**`

`**:START**`

`**:: Customize CMD Window**`

`**TITLE HumanStuff TexConv Batch Directory Script v1.0.2**`

`**PROMPT $G**`

`**COLOR 04**`

`**CLS**`

`**:: Make The Folders**`

`**IF NOT EXIST &quot;%@InputFolder%&quot; MKDIR &quot;%@InputFolder%&quot;**`

`**IF NOT EXIST &quot;%@OutputFolder%&quot; MKDIR &quot;%@OutputFolder%&quot;**`

`**::Run TexConv.exe**`

`**::-srgb was added because PNG images were getting high contrast colors**`

`**::Sorry about the messy code but this was harder to do than it sounds**`

`**FOR /R &quot;%@InputFolder%&quot; %%i IN (\*.\*) DO (**`

`**set word=%@OutputFolder%**`

`**set str=%%~dpi**`

`**CALL :REPLACESTRING**`

`**SET @IFOL=!@OSTRING!**`

`**CALL :MKFOL**`

`**SET @ISTRING=%%i**`

`**CALL :TexConv01**`

`**)**`

`**PAUSE**`

`**GOTO SCRIPTEND**`

`**:MKFOL**`

`**IF NOT EXIST &quot;%@IFOL%&quot; (**`

`**MKDIR &quot;%@IFOL%&quot;**`

`**)**`

`**GOTO SCRIPTEND**`

`**:TexConv01**`

`**IF NOT &quot;%@LOGO%&quot;==&quot;&quot; SET @LOGO=-nologo**`

`**&quot;%@TEXCONVEXE02%&quot; %@LOGO% -srgb -nogpu -pow2 -vflip -if triangle -bc u -f %@FORMAT% &quot;%@ISTRING%&quot; -o &quot;%@OSTRING%&quot; -y**`

`**ECHO:**`

`**SET @LOGO=**`

`**GOTO SCRIPTEND**`

`**:REPLACESTRING**`

`**call set str=%%str:%@InputFolder%=%word%%%**`

`**set @OSTRING=!str:~0,-1!**`

`**GOTO SCRIPTEND**`

`**:SCRIPTEND**`

![](RackMultipart20201007-4-d7hlgx_html_64e16f941a5ada07.gif)

**YOU CAN ALSO UNCOMPRESS .dds BACK TO tiff or exr **

![](RackMultipart20201007-4-d7hlgx_html_64e16f941a5ada07.gif)

##  [UNITY ENHANCED CRUNCH:](https://github.com/Unity-Technologies/crunch/tree/unity) Hard to find &quot;newest version/branch&quot; URL: [https://github.com/Unity-Technologies/crunch/tree/unity](https://github.com/Unity-Technologies/crunch/tree/unity)

* _**WHEN &quot;LEAST RESOURCES USED BY TARGET&quot; (in our case the &quot;end user&quot; of the texture etc) TRUMPS QUALITY...NOTHING MATCHES THIS!**_


##  **&quot;VVVV&#39;s&quot; DDS Converter:****  **[here](https://vvvv.org/contribution/dds-converter)URL: [https://vvvv.org/contribution/dds-converter](https://vvvv.org/contribution/dds-converter)

* Its the old &quot;DDS Converter 2.1&quot; updated!, Combined with MS tool **its good for BULK**

##  [**IrfanView64**](https://www.irfanview.com/64bit.htm)([full plugins](https://www.irfanview.com/plugins.htm#UpdatedPlugins)) &amp; [**XnView Classic**](https://www.xnview.com/en/xnview/)** (USE Extended)**, plus [**XnView MP**](https://www.xnview.com/en/xnviewmp/) (for plugins)

* These 2 (well 3) viewers can see ANYTHING! They have great tools tool. _But 99% only for viewing._

## **XnConvert** _:_ [here](https://www.xnview.com/en/xnconvert/) URL: [https://www.xnview.com/en/xnconvert/](https://www.xnview.com/en/xnconvert/)

* **NOTHING** handles what this does_, as well. _**I tested this to make 1000 (all copies) DXT1-BC1 heads frpm webp files in SECONDS! (on a Ryzen 5 3600XT). It doesnt have options for DXT encoding, just auto BC1/BC1a, &amp; it doesnt do mipmapping, &amp; it &quot;pure CPU&quot;..But it auto detects alpha and uses DXT1a (BC1 with 1bit alpha)**

##  [**RIOT**](https://riot-optimizer.com/) **&amp;** [**Caesium Image Compressor**](https://saerasoft.com/caesium/) **Tools** :

* The best combo, hands down

##  [**Quixel Studio**](https://alternativeto.net/software/quixel-suite/) **, ** [**AwesomeBump**](https://github.com/kmkolasinski/AwesomeBump) **&amp;** [**xNormal**](https://xnormal.net/) ** Tools** :

* The best combo for normals, with Paint.net&#39;s normal plugin, hands down

# **MUST HAVE&#39;s for Easy of life:****  **

**\* If you need more 100% FREE Cloud storage, VPN, or Emails Message me, I can supply you with over 3TB free (**_ **requires 19+ Cloud providers, 4 on list will give you** _ _ **1.15TB EASY &amp; FREE** _**)**

###  [**YMail**](https://login.yahoo.com/?.src=ym&amp;.partner=none&amp;.lang=en-CA&amp;.intl=ca&amp;.done=https%3A%2F%2Fmail.yahoo.com%2Fd%3F.intl%3Dca%26.lang%3Den-CA%26.partner%3Dnone%26.src%3Dfp%26activity%3Duh-mail%26pspid%3D2142623533): **1TB FREE CLOUD**   **Yahoo mail gives us up to 1 TB of free storage, ** plus a nice, fairly well &quot;accepted&quot; secondary email._ **How to use it?** __ ** \&lt; LINK, Basically limitless document, file, web linketc, etc storage** _
###  [**Ninite**](https://ninite.com/) **:**  [MY PICKS take this link](https://ninite.com/.net4.8-7zip-adoptjava8-adoptjavax11-adoptjavax8-air-blender-classicstart-googlebackupandsync-handbrake-imgburn-inkscape-irfanview-krita-libreoffice-notepadplusplus-paint.net-python-python3-pythonx3-qbittorrent-revo-sharex-silverlight-spybot2-sumatrapdf-teracopy-vlc-vscode-xnview/). An all in one installer:AUTO INSTALLER/UPDATER! SAFE! FREE! ** AWESOME CHECK IT OUT** _ **NOW** _ **lol**
###  [**NTlite**](https://www.ntlite.com/) **: I** ntegrate updates, drivers, automate Windows &amp; apps setup. Speedup Windows based dev tasks &amp; have it all set for the next time. Optionally remove OS components, simplify installs. Reduce attack vectors, free up drive space. You can do all on your existing Windows in-place, no re-install
###  [**Abiword**](https://www.abisource.com/downloads/abiword/2.8.6/Windows/): v2.86 is last for Windows. Because we dont need LibreOffice for &quot;simple&quot; rich text. ITS like 500% faster, ever better than Jarte for &quot;speed&quot;
###  [**Sumatra PDF**](https://www.sumatrapdfreader.org/free-pdf-reader.html): Same reason as Abiword, SPEED &amp; SIZE
###  [**O&amp;O RegEditor**](https://www.oo-software.com/en/ooregeditor): Because like Ram, Page file, defragmentation &amp; all the other &quot;basics&quot;, MS Stopped caring in the Year 2000
###  [**Auslogic Disk Defrag Free**](https://www.auslogics.com/en/software/disk-defrag/) **:** The best defragger for Windows &amp; SSD&#39;s. Its also 100% free, like they did with page file &amp; ram, MS just stopped caring in the year 2000
###  [_ **DirectX** _](https://www.microsoft.com/en-ca/download/details.aspx?id=35) _ **&amp; Drivers** _: I can not stress this enough. Update these OFTEN, from the website&#39;s of makers not Windows update. _ **&quot;Studio/Artist Driver packs&quot; are in fact better for artists..wow** _
###  [**BLEACHBIT**](https://www.bleachbit.org/): _SO GOOD, IT WAS ONCE USED FOR EVIL? (RUMOURS SAY)_ CCleaner would be deleted by this as &quot;junk&quot;
###  [**Classic Shell**](http://www.classicshell.net/): unless your first windows was Windows 8....
###  [**CleanMem**](http://www.pcwintech.com/cleanmem): Cause MS stopped saving you ram with windows 98se, after that they just said &quot;buy more&quot;
###  [**Bulk Rename utility** :](https://www.bulkrenameutility.co.uk/Download.php) OMG the time saved...the time...
###  [**DoubleCommander**](https://doublecmd.sourceforge.io/) **,** [**QT build beta**](https://doublecmd.sourceforge.io/site/eng/snapshots.html): Again the time and confusion it saves to have a tabbed double pane file explorer. (the Qt beta is only so it can &quot;match themes&quot;, like dark theme in windows 7+, beta isnt needed if you dont care)
###  [**Notepad++**](https://notepad-plus-plus.org/downloads/): \&lt; this should be everything that you dont use LibreOffice for. **Its also a (not so) &quot;simple&quot; IDE**
###  [**LibreOffice**](https://www.libreoffice.org/download/download/): MS Office ++...enough said. Its better than Jatre, has plugins out the...umm...documents folder
###  [**Pcloud**](https://www.pcloud.com/download-free-online-cloud-file-storage.html): Not the best, but FREE 10GB more? Plus you can stream music and, with some playing, video directly from it
###  [**Mega**](https://mega.nz/): _ **50gb cloud free, with auto upload?** _ too useful for backups
###  [**Degoo**](https://degoo.com/): _ **100GB cloud default free...more** _?, without referrals +125mb per day (+0.5gb per referral), if you watch a video ad, on mobile, max 1TB. Lacks Megas ability to deal with files over 100mb ( **split zip big files @ 97mb per &quot;part&quot;** )
###  [**Brave**](https://brave.com/inf763): A safe but fast web browser. Uses anything Chrome does. Has better security than Firefox
###  [**Kaspersky AV Free**](https://usa.kaspersky.com/free-antivirus): If you use nothing but this, at least its very good.
### - [**SpyBot S&amp;D Free**](https://www.safer-networking.org/products/spybot-free-edition/): You must immunize! why get infected, to clean, then infected again next week?  **A super good malware scanner too **
### [**CPU-Z**](https://www.cpuid.com/softwares/cpu-z.html) **/** [**GPU-Z**](https://www.techpowerup.com/gpuz/): simple, compact, informative about the system your looking at.
### [**7Zip**](https://www.7-zip.org/): Zip method: Zip \&gt; Deflate64 (A 32BIT CPU WITH &quot;64BIT SUPPORT&quot; IS FINE WITH THIS) \&gt; Max word size \&gt; max compression. = smallest files with no corruption. Normal windows Winzip can see/unzip this (CKAN too)
### [**MSI AFTERBURNER**](https://www.msi.com/page/afterburner) **&amp; KOMBUSTOR, + AMD/NVIDIA/INTEL &quot;CPU/GPU TOOLS&quot;** : Get the most out of your system safely. **Test the result before use! 115% stock is considered &quot;average/safe&quot;, ** _ **as &quot;a rule of thumb&quot;** _ ** **
### [**Redo Rescue**](http://redorescue.com/) **&amp;** [**Rescucezilla**](https://rescuezilla.com/) **:**  Because Clonezillia has no GUI &amp; Iperius isnt user friendly, **this is an easy backup solution combo (output to your mega drive &quot;local folder&quot; and/or degoo cloud, &quot;split zip&quot; it, @ 97mb &quot;parts&quot;, need be)**
### [**Joplin**](https://joplinapp.org/): Logs, note, super hidden info/link....logs...to do&#39;s... lists... etc ** that you cant lose. ** _ **Basically limitless document/web link storage** _
### [**AIO Run times**](https://www.sereby.org/site/All%20in%20One%20Runtimes%26lang=en): [LINK](https://www.sereby.org/site/All%20in%20One%20Runtimes%26lang=en) so useful I&#39;m linking it. This is 90% of the run-times even an advanced user should need.
### [**HWiNFO**](https://www.hwinfo.com/download/): EXPANSIVE INFO.Cause you really need to see details that other monitors dont give you
### [**Cmdr**](https://cmder.net/): Run powershell...run... This is a real cmd prompt tool...

## **&quot;CRAZY POWER USER&quot; TOOLS, for &quot;Advanced users&quot;:**

### **\* ** [**WinSCP**](https://winscp.net/eng/index.php): FTP the, better, easy way
### **\*** [**Visual Studio 2019**](https://visualstudio.microsoft.com/): Viewing .cs projects. SUPER informative. **&quot;The IDE / Scripting tool&quot;, unless your a huge Mac head or Linux guru...**
### **\*** [**Pandoc**](https://pandoc.org/installing.html) **: Document Converter; RichText to MarkDown &amp; Wikimedia, plus. If you need to convert files from one markup format into another, pandoc is your swiss-army knife. Pandoc can convert between many formats.**
**\* ** Just follow the rules of &quot;what markdown can do&quot;, formatting wise (common &quot;Lorem ipsum&quot;, aka &quot;gibberish/dummy&quot; entry, the areas for imgur images inserts), inside libreoffice, **life saver **
### **\*** [**HxD**](https://mh-nexus.de/en/hxd/) **: CONFUSING, POWERFUL, a &quot;Hex editor&quot;**
### **\*** [**MS DirectX &quot;ToolKits&quot;**](https://walbourn.github.io/directx-tool-kit-for-directx-12/) **:** [**h**](https://walbourn.github.io/directx-tool-kit-for-directx-12/) **https://github.com/Microsoft/DirectXTK/ &amp; GET BOTH** DirectX11 XTK &amp; DirectTEX TOOL &quot;REAL&quot; DirectX &quot;mode&quot; testing (like your GPU is DX12, you want to test DX9c, 10.x or 11.x) **READ this info**  [https://walbourn.github.io/directx-tool-kit-for-directx-12/](https://walbourn.github.io/directx-tool-kit-for-directx-12/)
### **\*** [**Mint Linux:**](https://linuxmint.com/) Simple, current, popular, well supported. Good dual boot option. &quot;REAL&quot; OpenGL testing (Unless your a Mac user)
### **\*** [**Genie**](https://www.geany.org/): Notepad++&#39;s &quot;big bro&quot;

## Showing off:

### [**Imgur**](https://imgur.com/): Because instagram is... well not for this type of stuff... and its awesome. _ **Basically limitless image storage.** _
### [**ImgBB**](https://imgbb.com/) **: Any Format,**  what Imgur cant do, this can! APNG &amp; GIF move over **Animated WebP** _ **is here** _ _ **Basically limitless image storage 2.** _
### [**ShareX**](https://getsharex.com/): Nothing takes an &quot;easy custom&quot; screenshot like shareX, nothing.
### [**OBS**](https://obsproject.com/): Its THE streaming software, super supported
### [**Kdenlive**](https://kdenlive.org/en/): This is &quot;easy pro level&quot; video edition software. Very well supported by user base
### [**PeerTube**](https://joinpeertube.org/): Cause Youtube has...odd policies. _ **Basically limitless video storage** _

​