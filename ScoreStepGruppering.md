Bådene bliver grupperet ud fra deres score som de får fra sorteringen.<Br>
Den største score trækkes fra den mindste score og der divideres med antal løb, for at få det delta som ligger imellem hver løb.

$\Delta_{Score} = Max_{Score} - Min_{Score}$

$\Delta_{Løb} = \Large\frac{\Delta_{Score}}{Antal_{Løb}}$

Her fås så det delta som det er imellem hver gruppe/løb. 

Bådene bliver derefter grupperet efter følgende algoritme:

``` C#
i = 1
current = min_score + Delta_Løb
foreach( boat in boatList )
   {
      boat.GroupeId = i
      if(boat.score > current)
      {
         current += Delta_Løb
         i++
      }
   }
```

Nedenfor er et eksempel:

Antal løb = 3<Br>
Maks = 30<Br>
Min = 1<Br>
Delta Score = 29<Br>
Delta Løb = 9.6667
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/juliu/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/juliu/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
-->
</head>

<body link="#0563C1" vlink="#954F72">



Båd nr | Score | Current | Løb nr
-- | -- | -- | --
1 | 1 | 10,66666667 | 1
2 | 3 | 10,66666667 | 1
3 | 4 | 10,66666667 | 1
4 | 7 | 10,66666667 | 1
5 | 10 | 10,66666667 | 1
6 | 14 | 20,33333333 | 2
7 | 20 | 20,33333333 | 2
8 | 22 | 30 | 3
9 | 30 | 30 | 3



</body>

</html>
