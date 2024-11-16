## Overview
I'm going to assume you already know how to take the DLC.cia and get the NCCH containers, etc. But for the same of completeness, I'm going to show you my method for completeness sake.

## What you will need:
1. Get the latest versions of [ctrtool and makerom](https://github.com/3DSGuy/Project_CTR/releases)
2. [Fire Emblem Archive Tool](https://github.com/SciresM/FEAT/releases) Is this 7 year old tool still relevant?
3. [RomFS Builder](https://github.com/SciresM/RomFS-Builder/releases) Again, is there better options now?

## Extraction
1. I extracted the `FE_FATES_uncensored_v1.1.cia` using the command:
```
ctrtool -p --contents=DLC FE_FATES_DLC_uncensored_v1.1.cia
```
This generates a bunch of NCCH archives labeled `DLC.00XX.000000YY`. 
There's also a lot of junk DLC archives we don't need that we can exclude when we rebuild.

2. I then used the following command to extract the DLC `romfs.bin`:
```
ctrtool -p --romfs=romfs.bin DLC.00XX.000000YY
```
and then this command to extract the contents of the `romfs.bin` into a folder:
```
ctrtool --romfsdir=FolderName romfs.bin
```

3. Use FEAT to decompress/recompress the text.
## Rebuilding NCCH container
1. Use RomFS Builder to create a new `romfs.bin` from `FolderName`.
2. Copy and paste this into notepad and save it as `DLC.rsf`:
```
BasicInfo:
  Title                   : Fire Emblem if
  CompanyCode             : 00
  ProductCode             : CTR-M-BFXJ-00
  ContentType             : Application # Application / SystemUpdate / Manual / Child / Trial

TitleInfo:
  UniqueId                : 0x012dc
  Category                : AddOnContents # Application / SystemApplication / Applet / Firmware / Base / DlpChild / Demo / Contents / SystemContents / SharedContents / AddOnContents / Patch / AutoUpdateContents
```
3. Use the following command in cmd to rebuild a new DLC NCCH container:
```
makerom -f ncch -target t -rsf DLC.rsf -romfs romfs.bin -o DLC.00XX.000000YY
```

## Editing the descriptions in the DLC menu
1. Extract the ExeFS into `ContentInfoExefs.bin` using this command:
```
ctrtool --exefs=ContentInfoExefs.bin DLC.0000.0000006b
```
2. Extract the contents of `ContentInfoExefs.bin` into a folder with:
```
ctrtool -t exefs --exefsdir=ContentInfoExefs ContentInfoExefs.bin
```
3. Drag the `icon.bin` into the main project directory with the other tools.
4. Extract the RomFS into `ContentInfoRomfs.bin` using this command:
```
ctrtool --romfs=ContentInfoRomfs.bin DLC.0000.0000006b
```
5. Extract the contents of `ContentInfoRomfs.bin` into a folder with:
```
ctrtool --romfsdir=ContentInfoRomfs ContentInfoRomfs.bin
```
6. You can now edit the titles of the DLC via Hex editing in `ContentInfoArchive_JPN_ja.bin`.
7. In order to rebuild the NCCH for the DLC menu, use RomFS Builder to make a new `ContentInfoRomfs.bin` from the `ContentInfoFomfs` folder.
8. Use the following command to create the new NCCH container:
```
makerom -f ncch -target t -rsf DLC.rsf -icon icon.bin -romfs ContentInfoRomfs.bin -o DLC.0000.0000006b
```
## Let's make a DLC.cia
1. Paste this into a separate notepad file and call it `rom.rsf`:
```
Option:
  MediaFootPadding: true
  EnableCrypt: false
SystemControlInfo:
  SaveDataSize: $(SaveSize)K
```
2. Paste this command into cmd to make a whole new `DLC.cia`:
```
makerom -f cia -rsf rom.rsf -o FE_Fates_Uncensored_NEW.cia -ckeyid 0 -major 0 -minor 17 -micro 0 -DSaveSize=0 -dlc -i DLC.0000.0000006b:0x0000:0x0000006b -i DLC.0001.00000017:0x0001:0x00000017 -i DLC.0002.00000018:0x0002:0x00000018 -i DLC.0003.00000019:0x0003:0x00000019 -i DLC.0004.0000001a:0x0004:0x0000001a -i DLC.0009.0000001c:0x0009:0x0000001c -i DLC.000A.0000001d:0x000A:0x0000001d -i DLC.000B.00000042:0x000B:0x00000042 -i DLC.000C.0000001f:0x000C:0x0000001f -i DLC.000D.00000020:0x000D:0x00000020 -i DLC.000E.00000029:0x000E:0x00000029 -i DLC.000F.0000003f:0x000F:0x0000003f -i DLC.0010.00000040:0x0010:0x00000040 -i DLC.001D.00000038:0x001D:0x00000038 -i DLC.001E.00000039:0x001E:0x00000039 -i DLC.001F.0000003a:0x001F:0x0000003a -i DLC.0027.0000004a:0x0027:0x0000004a -i DLC.0028.00000057:0x0028:0x00000057 -i DLC.0031.0000005e:0x0031:0x0000005e -i DLC.0032.0000005f:0x0032:0x0000005f -i DLC.0033.0000005a:0x0033:0x0000005a -i DLC.0035.00000061:0x0035:0x00000061 -i DLC.0036.00000063:0x0036:0x00000063 -i DLC.0037.0000006c:0x0037:0x0000006c -i DLC.0038.00000065:0x0038:0x00000065 -i DLC.0039.00000066:0x0039:0x00000066 -i DLC.003A.00000067:0x003A:0x00000067 -i DLC.003B.0000006d:0x003B:0x0000006d -i DLC.003C.0000006e:0x003C:0x0000006e -i DLC.003D.0000006f:0x003D:0x0000006f
```
## I now realize the error of my ways
I now remember the difficulties you mentioned about creating a working DLC cia. For whatever reason, I was able to install the `FE_Fates_Uncensored_NEW.cia` I created through this method with zero issues on a real 3DS. However, on Citra and Lime3DS, installing the newly created DLC does not install correctly. The way I had to get around it was installing the original DLC and just manually copy-pasting the 000000XX.app files to the DLC folder and that worked. It's crude, but it worked.
![image](https://github.com/user-attachments/assets/5436f77b-254d-4915-8802-25b7c58d72ab)
