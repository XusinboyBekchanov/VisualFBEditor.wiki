### Version Compatibility
<table>
<thead>
<tr class="header">
<th>Visual FB Editor</th>
<th>MyFbFramework</th>
<th>FreeBASIC Compiler</th>
</tr>
</thead>
<tbody>
<tr class="even">
<td>1.3.7</td>
<td>1.3.7</td>
<td>1.10.1</td>
</tr>
<tr class="even">
<td>1.3.6</td>
<td>1.3.6</td>
<td>1.10.1</td>
</tr>
<tr class="even">
<td>1.3.5</td>
<td>1.3.5</td>
<td>1.10.0</td>
</tr>
<tr class="even">
<td>1.3.4</td>
<td>1.3.4</td>
<td>1.09.0</td>
</tr>
<tr class="even">
<td>1.3.3</td>
<td>1.3.3</td>
<td>1.09.0</td>
</tr>
<tr class="even">
<td>1.3.2</td>
<td>1.3.2</td>
<td>1.09.0</td>
</tr>
<tr class="even">
<td>1.3.1</td>
<td>1.3.1</td>
<td>1.09.0</td>
</tr>
<tr class="even">
<td>1.3.0</td>
<td>1.3.0</td>
<td>1.09.0</td>
</tr>
<tr class="even">
<td>1.2.9</td>
<td>1.2.9</td>
<td>1.08.1</td>
</tr>
<tr class="even">
<td>1.2.8</td>
<td>1.2.8</td>
<td>1.07.3</td>
</tr>
<tr class="even">
<td>1.2.7</td>
<td>1.2.7</td>
<td>1.07.1</td>
</tr>
<tr class="even">
<td>1.2.6</td>
<td>1.2.6</td>
<td>1.07.1</td>
</tr>
<tr class="even">
<td>1.2.5</td>
<td>1.2.5</td>
<td>1.07.1</td>
</tr>
<tr class="even">
<td>1.2.4</td>
<td>1.2.4</td>
<td>1.07.1</td>
</tr>
<tr class="even">
<td>1.2.3</td>
<td>1.2.3</td>
<td>1.07.1</td>
</tr>
<tr class="even">
<td>1.2.2</td>
<td>1.2.2</td>
<td>1.06.0</td>
</tr>
<tr class="even">
<td>1.2.1</td>
<td>1.2.1</td>
<td>1.06.0</td>
</tr>
<tr class="even">
<td>1.2.0</td>
<td>1.2.0</td>
<td>1.06.0</td>
</tr>
<tr class="even">
<td>1.1.0</td>
<td>1.1.0</td>
<td>1.06.0</td>
</tr>
<tr class="even">
<td>1.0.3.42</td>
<td>1.0.2.21</td>
<td>1.05.0</td>
</tr>
<tr class="even">
<td>1.0.2.1723</td>
<td>1.0.2.21</td>
<td>1.05.0</td>
</tr>
<tr class="even">
<td>1.0.2.1400</td>
<td>1.0.2.1</td>
<td>1.05.0</td>
</tr>
<tr class="even">
<td>1.0.2.1398</td>
<td>1.0.2</td>
<td>1.05.0</td>
</tr>
<tr class="even">
<td>1.0.2.1389</td>
<td>1.0.2</td>
<td>1.05.0</td>
</tr>
<tr class="even">
<td>1.0.2</td>
<td>1.0.2</td>
<td>1.05.0</td>
</tr>
<tr class="even">
<td>1.0.1</td>
<td>1.0.1</td>
<td>1.05.0</td>
</tr>
<tr class="even">
<td>1.0.0</td>
<td>1.0.0</td>
<td>1.05.0</td>
</tr>
</tbody>
</table>

### Compilation:

To compile use the following command lines:

#### For Windows 32-bit:
```shell
  cd Path_to_VisualFBEditor/src
  fbc "VisualFBEditor.bas" -s gui -x "../VisualFBEditor32.exe" "VisualFBEditor.rc" -i "Path_to_VisualFBEditor/Controls/MyFbFramework"
  cd Path_to_VisualFBEditor/Controls/MyFbFramework/mff
  fbc -b "mff.bi" "mff.rc" -dll -x "../mff32.dll"
```
#### For Windows 32-bit (for gtk2):
```shell
  cd Path_to_VisualFBEditor/src
  fbc "VisualFBEditor.bas" -s gui -x "../VisualFBEditor32_gtk2.exe" "VisualFBEditor.rc" -d __USE_GTK__ -i "Path_to_VisualFBEditor/Controls/MyFbFramework" -p "Path_to_msys2\msys32\mingw32\lib"
  cd Path_to_VisualFBEditor/Controls/MyFbFramework/mff
  fbc -b "mff.bi" "mff.rc" -dll -x "../mff32_gtk2.dll" -d __USE_GTK__ -p "Path_to_msys2\msys32\mingw32\lib"
```
#### For Windows 32-bit (for gtk3):
```shell
  cd Path_to_VisualFBEditor/src
  fbc "VisualFBEditor.bas" -s gui -x "../VisualFBEditor32_gtk3.exe" "VisualFBEditor.rc" -d __USE_GTK__ -d __USE_GTK3__ -i "Path_to_VisualFBEditor/Controls/MyFbFramework" -p "Path_to_msys2\msys32\mingw32\lib"
  cd Path_to_VisualFBEditor/Controls/MyFbFramework/mff
  fbc -b "mff.bi" "mff.rc" -dll -x "../mff32_gtk3.dll" -d __USE_GTK__ -d __USE_GTK3__ -p "Path_to_msys2\msys32\mingw32\lib"
```
#### For Windows 64-bit:
```shell
  cd Path_to_VisualFBEditor/src
  fbc "VisualFBEditor.bas" -s gui -x "../VisualFBEditor64.exe" "VisualFBEditor.rc" -i "Path_to_VisualFBEditor/Controls/MyFbFramework"
  cd Path_to_VisualFBEditor/Controls/MyFbFramework/mff
  fbc -b "mff.bi" "mff.rc" -dll -x "../mff64.dll"
```
#### For Windows 64-bit (for gtk2):
```shell
  cd Path_to_VisualFBEditor/src
  fbc "VisualFBEditor.bas" -s gui -x "../VisualFBEditor64_gtk2.exe" "VisualFBEditor.rc" -d __USE_GTK__ -i "Path_to_VisualFBEditor/Controls/MyFbFramework" -p "Path_to_msys2\msys32\mingw64\lib"
  cd Path_to_VisualFBEditor/Controls/MyFbFramework/mff
  fbc -b "mff.bi" "mff.rc" -dll -x "../mff64_gtk2.dll" -d __USE_GTK__ -p "Path_to_msys2\msys32\mingw64\lib"
```
#### For Windows 64-bit (for gtk3):
```shell
  cd Path_to_VisualFBEditor/src
  fbc "VisualFBEditor.bas" -s gui -x "../VisualFBEditor64_gtk3.exe" "VisualFBEditor.rc" -d __USE_GTK__ -d __USE_GTK3__ -i "Path_to_VisualFBEditor/Controls/MyFbFramework" -p "Path_to_msys2\msys32\mingw64\lib"
  cd Path_to_VisualFBEditor/Controls/MyFbFramework/mff
  fbc -b "mff.bi" "mff.rc" -dll -x "../mff64_gtk3.dll" -d __USE_GTK__ -d __USE_GTK3__ -p "Path_to_msys2\msys32\mingw64\lib"
```
#### For Linux 32-bit (for gtk2):
```shell
  cd Path_to_VisualFBEditor/src
  fbc "VisualFBEditor.bas" -x "../VisualFBEditor32_gtk2" -i "Path_to_VisualFBEditor/Controls/MyFbFramework"
  cd Path_to_VisualFBEditor/Controls/MyFbFramework/mff
  fbc -b "mff.bi" -dll -x "../libmff32_gtk2.so"
```
#### For Linux 32-bit (for gtk3):
```shell
  cd Path_to_VisualFBEditor/src
  fbc "VisualFBEditor.bas" -x "../VisualFBEditor32_gtk3" -i "Path_to_VisualFBEditor/Controls/MyFbFramework" -d __USE_GTK3__
  cd Path_to_VisualFBEditor/Controls/MyFbFramework/mff
  fbc -b "mff.bi" -dll -x "../libmff32_gtk3.so" -d __USE_GTK3__
```
#### For Linux 64-bit (for gtk2):
```shell
  cd Path_to_VisualFBEditor/src
  fbc "VisualFBEditor.bas" -x "../VisualFBEditor64_gtk2" -i "Path_to_VisualFBEditor/Controls/MyFbFramework"
  cd Path_to_VisualFBEditor/Controls/MyFbFramework/mff
  fbc -b "mff.bi" -dll -x "../libmff64_gtk2.so"
```
#### For Linux 64-bit (for gtk3):
```shell
  cd Path_to_VisualFBEditor/src
  fbc "VisualFBEditor.bas" -x "../VisualFBEditor64_gtk3" -i "Path_to_VisualFBEditor/Controls/MyFbFramework" -d __USE_GTK3__
  cd Path_to_VisualFBEditor/Controls/MyFbFramework/mff
  fbc -b "mff.bi" -dll -x "../libmff64_gtk3.so" -d __USE_GTK3__
```
#### Sample bat file:
```shell
REM Sample Windows 64 bit Build

REM CHANGE YOUR SETUP / PATHS

REM Change path to the VisualFBEditor source

c:

cd "C:\FreeBasic\Projects\VisualFBEditor-master\src"

REM A Copy of the MyFbFramework was also placed to

REM "C:\FreeBasic\Projects\VisualFBEditor-master\Controls\MyFbFramework"

REM the 64 bit FreeBasic compiler is located in

REM "C:\FreeBasic\X64\fbc.exe"

REM "Version 1.08.0 64 bit Windows build"

REM BUILD COMMAND

"C:\FreeBasic\X64\fbc.exe" "VisualFBEditor.bas" "VisualFBEditor.rc" -s gui -x "../VisualFBEditor64.exe" -i "C:\FreeBasic\Projects\VisualFBEditor-master\Controls\MyFbFramework"

REM Change path to the MyFbFramework source

cd "C:\FreeBasic\Projects\VisualFBEditor-master\Controls\MyFbFramework\mff"

"C:\FreeBasic\X64\fbc.exe" -b "mff.bi" "mff.rc" -dll -x "..\mff64.dll"
```
__