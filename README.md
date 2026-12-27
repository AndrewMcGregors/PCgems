#	PCgems
<p>
<br>
        PCgems is an emulator and virtual museum of little hardware 
and software gems from the 80s and 90s based on SWEET.<br>
	PCgems has a friendly and easy to use interface, supports more
than 300 preconfigured models of IBM and compatible machines and 
adds a lot of picture and info about the emulated hardware.<br>
	All XT machines are equipped with 512/640 Kb of RAM and 10 Mb 
MFM/RLL hard disc; LCC 68 based machines have 1024/4096 Kb of RAM 
and 10/20 Mb IDE/ESDI hard disc; QFP 100 and PGA 132 machine have up to
16 Mb of RAM and 20/40 Mb IDE/SCSI hard disc; other AT machines from
Socket 1 to Socket 370 have customizable RAM/DISC size through the machine bios setup.<br>
	It is also possible to add photos and images of favourite
hardware and look them inside the emulator together with the machine.<br>
	PCgems is particularly suitable for those who need to quickly move the installation from one machine to another and access resources rapidly and efficiently; its folder contains everything needed for proper operation.<br>
	Available in six languages.
<br><br>
</p>
<br>
<p><img src="PCgems1.jpg">
<br><br>
</p>
<p>

	INSTALLATION
<br><br>
	- Download from the /Packages repository the PCgems Main Pack
and unpack it in your favourite folder (Ex: C:\Apps\PCgems);<br>
	- Download (optionally) from the /Packages repository the PCgems 
Picture Pack and unpack it in the PCgems folder, eventually 
merging existing folder (Ex: C:\Apps\PCgems\pics);<br>
	- Download (optionally) from the /Packages repository the PCgems 
Small Games Pack and unpack it in the PCgems folder, eventually 
merging existing folder (Ex: C:\Apps\PCgems\floppy);<br>
	- Download (optionally) from the /Packages repository the PCgems 
Small Cassette Pack and unpack it in the PCgems folder, eventually 
merging existing folder (Ex: C:\Apps\PCgems\cassette);<br>
    - Put roms (.bin, .vid, ...) in the /roms folder;<br>
	- Put cdrom images (.cue, .iso) in the /cd folder;<br>
	- Put floppy disc images (.img) in the /floppy folder;<br>
	- Put cassette images (.wav, .pzx) in the /cassette folder;<br>
	- Put photos (.bmp 4:3) in the /photo folder;<br>
<br>
NOTE: For security reasons, please download PCgems Packs exclusively from my GitHub
/Packages repository. Do not use packages found elsewhere on the web.
<br><br>
</p>
<br>
<p><img src="PCgems2.jpg">
<br><br>
</p>

<p>
	EMULATION
<br><br>
	- In the PCgems folder, start the edition that best fit
with your machine (32 bit or 64 bit); the PCgems Configuration 
Manager window will open;<br>
	- In the PCgems Configuration Manager, click on the top 
right icon with the computer picture; the PCgems Model Selection
dialog window will open;<br>
	- In the PCgems Model Selection dialog window, select 
the desired model in the left box; on the right you can find 
some boxes to filter the machine list based on chipset, bios, 
manufacturer, year, ecc...<br>
	- Once selected the desired machine, click the bottom
icon  with the save-to-disc picture; this will return to the
PCgems Configuration Manager;<br>
	- In the PCgems Configuration Manager, click on the top 
middle icon with the play-arrow picture; this will launch the
emulator;<br>
	- Once the PCgems Emulation Box starts, you can open 
the PCgems Remote Control by clicking the green button on the top
left; there you can find more options to pause the emulator (hand 
icon), reset the emulator (flash icon), insert/remove floppy
(floppy icon), ecc...<br>
<br>
</p>
<br>
<p><img src="PCgems3.jpg">
<br><br>
</p>

<br>
<p>
	UTILIZATION
<br><br>
	PCgems is designed to be easy to use. <br>
All models come preconfigured and equipped with a partitioned and formatted
hard drive so you can start installing your operating system right away. <br>
However, if you are using an emulator for the first time, you may find it 
difficult to understand how it works or where the controls are located in 
the PCgems interface. <br>
	In that case, you can check out a brief tutorial in my 
GitHub /PCgems-tutorial repository 
where it is explained how to use PCgems to install an operating 
system on a Socket 7 machine in 40 simple steps.
</p>

<br><br>
<p><img src="PCgems4.jpg">
<br><br>
</p>

<p>
	COMPILATION
<br><br>
	The source code isn't available yet because I'm trying 
to clean it up and remove old and experimental parts to make it 
more readable for anyone who wants to use it; PCgems is also in 
preview because there are some tests to run and bugs to fix. 
After the testing phase is over, the full code will be available 
for compilation.<br>
	PCgems is very easy to compile; I wrote the code using
Microsoft Notepad and compiled it with a nuwen MinGW C compiler. I think people 
already know Microsoft Notepad, so I won't explain where to find it; the
nuwen MinGW Distro can be found at https://nuwen.net.
I used the 19.0 Distro (13.2.0 GNU compiler) for the 64 bit
release and at the moment it is still available on the website; for the
32 bit compiler I used the 14.1 Distro (6.3.0 GNU compiler) which is 
no longer available since it's quite old; I still think it's possible 
to contact the site authors and ask them for the Distro.<br>
	Once downloaded and installed the package, it is possible
to compile the source code. In the /src folder, the batch files
are available, eventually editing the path where the MinGW C 
compiler is located.
<br>
</p>
<br>
<p>
	PCgems works fine under Windows XP, Vista... Windows 11. 
	<br>
        I hope you enjoy it.
</p>
<br><br>


