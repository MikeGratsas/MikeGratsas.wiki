<H2>Introduction</H2>
<P>Developing software and designing images you often need to extract them from some external source, apply some transformations and conversions, save prepared images and then use in your developed applications. Performing these steps you can find useful some interesting features of <B>Sharp IMG Viewer 2008</B>.</P>
<B><P>Sharp IMG Viewer 2008</B> is a resource explorer which lets to open images, extract from various sources, save images in other formats, view image properties including metadata, and perform operations on selected images.</P>
<P>This article describes the methods available to import images from assemblies, archives, disk image files, virtual disk files, <I>Windows</I> executables, resources, compound and compiled help files. You are supposed to know main <I>Microsoft Windows</I> architecture principles.</P>
<B><P>Requirements</P>
<P>Sharp IMG Viewer 2008</B> is developed for the <I>.NET Framework 2.0</I> or later. I recommend you to install the latest the <I>.NET Framework 3.5 SP1</I> which includes the most recent fixes from Microsoft to use all features of <B>Sharp IMG Viewer 2008</B> including import from disk image files and virtual disk files based on <I>DiscUtils</I> library developed by Kenneth Bell.</P>
<P>Download the recent version from <A HREF="http://sites.google.com/site/sharpimg/viewer"><U>Sharp IMG Viewer 2008</U></A> website.</P>
<P>Please reference the <B>Sharp IMG Viewer 2008</B> documentation and readme file to become acquainted with hardware and software requirements and installation procedure.</P>
<H2>Import from image files</H2>
<P><B>Sharp IMG Viewer 2008</B> allows you to open all image file formats supported by <I>GDI+</I> (bitmaps, icons, and metafiles) as well as Windows cursors, animated cursors and AVI frames. Moreover you can import images from many additional file formats supported by <I>FreeImage</I> open source graphics library by choosing <B>File-&gt;Import-&gt;From Image File...</B> menu item.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/ImportMenu.jpg"></P>

<P>It is possible to select one or several image files and then press <B>Open</B> button to import them to <B>Sharp IMG Viewer 2008</B> main window.</P>
<P> </P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/ImportImage.jpg"></P>
<P>As you understand reading the <I>FreeImage</I> documentation in addition to standard monochrome, grayscale, palletized, RGB and RGBA bitmaps nonstandard UINT16, INT16, UINT32, INT32, FLOAT, DOUBLE, COMPLEX, RGB16, RGBA16, RGBF and RGBAF image storage types are handled. Camera RAW image files are imported as linear 48-bit RGB16 bitmaps.</P>

<H2>Import from executable files</H2>
<P>There are several executable file types containing embedded resources supported by <I>Windows</I>: 16-bit LE Virtual device drivers, 16-bit NE executables, 32-bit PE executables and 64-bit PE+ executables. All these types are supported by <B>Sharp IMG Viewer 2008</B>. For example, you can extract some nice images from the popular Skype dialer to include them to your application. You can use <B>Sharp IMG Viewer 2008</B> to preview resources by choosing <B>File-&gt;Import-&gt;From Executable...</B> menu item and selecting Skype.exe executable. Opening this file you will see a lot of resource items of various types.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/ExecutableBitmap.jpg"></P>

<P>You can change list view mode to details by selecting view menu above the resource list to see resource types. Your task is to select your needed images by pressing <I>UP</I> and <I>DOWN</I> keys or by clicking the mouse button on the list items. <B>Sharp IMG Viewer 2008</B> simplifies the task by displaying the resource preview immediately on selecting list item. You are also enabled to select preview mode from the combo box.</P>

<P><IMG SRC="https://mikegratsas.drivehq.com/guide/ExecutableVersion.jpg"></P>

<P><IMG SRC="https://mikegratsas.drivehq.com/guide/ExecutableString.jpg"></P>

<P>You may preview all standard resource types such as dialogs, menus, accelerators, version, manifest, string and message tables as well as decompiled <I>Delphi</I> forms from RCData resources.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/ExecutableDelphi.jpg"></P>

<P>Nevertheless you need to concentrate attention to bitmaps, cursors and icons. It must be pointed out cursors and icons with different dimensions and resolutions are shown as combined to groups unlike to other resource viewers. The purpose is to reduce a total number of items shown in the resource list. If you need to import an icon with specific dimensions or resolution you can extract this icon later after importing of entire icon group.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/ExecutableIcon.jpg"></P>

<P>It should be noticed some images can be stored as RCData or custom type resources. There is no need to perform any distinctive actions, you can select and preview them as usually.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/ExecutableRCData.jpg"></P>

<P>You also can find useful an opportunity to extract and save selected resources to some folder for further review. To use this feature press the <B>Extract to folder</B> button above the resource list and select a folder to extract resources.</P>
<H2>Import from .NET resources</H2>
<P><B>Sharp IMG Viewer 2008</B> allows you to decompile resource information from either binary files (*.resources) or XML files (*.resx). In order to view resources you should choose <B>File-&gt;Import-&gt;From Resource...</B> menu item and select .resources or .resx file. .NET resource files are often used by Windows form and control design tools, but .NET developers can include resource files with arbitrary data into their applications. You can import not only bitmaps, cursors and icons, but image lists also. Image lists containing sets of images are stored in resource files and can be deserialized using System.Windows.Forms.ImageListStreamer class.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/AssemblyImageList.jpg"></P>
<P>When your application is ready for localization and contains localizable user-interface elements strings needed for a particular culture are stored in culture-specific resource files and are then built into satellite assemblies.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/ResourceString.jpg"></P>
<I><P>WPF XAML</I> Forms introduced in .NET Framework 3.0 to describe user interfaces are translated into binary BAML files and then are embedded into the binary .resources files. You can use preview to display BAML files in decompiled form.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/AssemblyBaml.jpg"></P>
<H2>Import from .NET assemblies</H2>
<P>.NET assemblies can contain optional embedded resources stored in sections different from ordinary PE files. These resources are described by assembly manifest and can be extracted by <B>Sharp IMG Viewer 2008</B>. If you wish to read embedded resources packaged inside .NET assembly choose <B>File-&gt;Import-&gt;From Assembly...</B> menu item and select the assembly .exe or .dll file.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/AssemblyImage.jpg"></P>
<P>You can also explore embedded .resources files using mouse by double-clicking corresponding items.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/AssemblyForm.jpg"></P>
<P>Moreover as aforesaid you can extract and save selected resources to some folder pressing the <B>Extract to folder</B> button above the resource list.</P>
<H2>Import from archives</H2>
<P>Archives make it easy to group files and make transporting and copying these files faster. Archives are frequently used to store compressed files distributed by application installers for deployment purpose to reduce total package size. Archive files can be intended for backup purpose also. Compression methods and compression ratio used can vary depending from the archive type. Some archives can be encrypted using specified password. Java archive files and document files used by the latest <I>Office</I> applications have the structure of Zip archives. <B>Sharp IMG Viewer 2008</B> enables you to explore and decode files from the most important Zip, GZip, BZip2, Tar, Z, PPMd, 7z, LZMA, XZ, RAR, XAR, CPIO, Zstandard, Brotli, Snappy, LZ4, LZ5, Lizard, LZH, LZO, LZFSE, UNIX dump, Microsoft Cabinet, Encrypted APPX and WIM format archives, self-extracting Zip, 7z, Microsoft Cabinet archives as well as ISO, FAT, NTFS, SquashFS, Btrfs, XFS disk image files by choosing <B>File-&gt;Import-&gt;From Archive...</B> menu item. Therefore, as mentioned above, the executable files can be interpreted in three ways: as executable, as .NET assembly or as self-extracting archives.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/ArchiveImage.jpg"></P>
<P>You can preview both image files and text, XML, HTML, RTF, document, binary files depending from the file extension.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/ArchiveText.jpg"></P>
<P>Besides you can explore any archive and .NET resource files contained in the archive. You may display compressed, uncompressed size, modification time and compression method changing list view mode to details. Opening Microsoft WIM files introduced in Windows Vista you can see the XML data from the embedded manifest describing the file and the contained images.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/ArchiveWim.jpg"></P>
<H2>Import from RPM package files</H2>
<P>The RPM Package Manager (RPM) is a package management system that runs on Red Hat Enterprise Linux, CentOS, Fedora and many other Linux distributions. RPM makes it easier for you to distribute, manage, and update software that you create for Red Hat Enterprise Linux, CentOS, and Fedora.</P>
<P>An RPM package can contain an arbitrary set of files. Most RPM files are binary RPMs (or BRPMs) containing the compiled version of some software. There are also source RPMs (or SRPMs) containing the source code used to build a binary package.</P>
<P>RPM files have the following basic format of four sections:</P>
<UL>
<LI>The lead or file identifier</LI>
<LI>The signature, which can be used to ensure integrity and/or authenticity</LI>
<LI>The header, which contains metadata including package name, version, architecture, file list, etc.</LI>
<LI>Archive of the payload, the files to install, which usually is in CPIO format</LI>
</UL>
<P>You can open RPM package files by choosing <B>File-&gt;Import-&gt;From Package File...</B> menu item.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/RpmPackage.jpg"></P>
<P>To view the signature or header entry tag identifiers and the data select and double-click  corresponding sections. You can explore the compressed payload archive also.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/RpmHeader.jpg"></P>
<H2>Import from compound files and compiled HTML help files</H2>
<P>Compound document files (*.doc, *.xls, *.ppt ect.) were used by <I>Microsoft Office</I> applications such as Word, Excel, PowerPoint prior to version 2007, but these files are still frequently used so far. Moreover Microsoft Installer packages use the same compound file format. Compound document file consists of storages and streams to implement embedding and linking as explained in <I>OLE</I> documentation. Compiled HTML help files (*.chm) have different structure, but the content can be accessed using the same <I>IStorage</I> and <I>IStream</I> COM-interfaces. You can open either compound document files or compiled HTML help files by choosing <B>File-&gt;Import-&gt;From Compound File...</B> menu item.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/CompoundDoc.jpg"></P>

<P>To find embedded images you should find inner streams inside outer storage.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/CompoundImage.jpg"></P>

<P>You can explore compiled HTML help files in the same way as archives.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/CompoundChm.jpg"></P>

<P>Compound document files sometimes contain images and icons stored as streams as you can see in Microsoft Installer packages.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/CompoundMsi.jpg"></P>
<P>However, stream names can contain any special symbol. There are special purpose <I>\x0005SummaryInformation</I> and <I>\x0005DocumentSummaryInformation</I> streams used to store property sets, which can include title, subject, keywords, description, modification date etc. You can explore property sets double-clicking them using a mouse. Obviously, you may display property names and types changing list view mode to details. It should be noticed property sets can contain properties of type VT_CF with clipboard data to save thumbnail image information.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/CompoundPropSet.jpg"></P>
<H2>Import from virtual disk files</H2>
<P>Virtualization is a way to abstract applications and their underlying components away from the hardware supporting them and present a logical view of these resources. The most widely known virtualization implementations are provided by <I>Microsoft Virtual PC</I>, <I>Microsoft Virtual Server 2005 R2</I>, <I>Microsoft Windows Server 2008 Hyper-V</I>, <I>Vmware ESX Server</I>, <I>Sun xVM VirtualBox</I>, <I>Citrix XenServer Virtual Appliance</I>. To explore VMware VMDK, Sun VirtualBox VDI, Microsoft VHD, XenServer Virtual Appliance XVA virtual machine disk files and Simple Deployment Image files you should choose <B>File-&gt;Import-&gt;From Virtual Disk File...</B> menu item. You will see a list of virtual disk partitions with volume labels.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/VirtualVmdk.jpg"></P>
<P>Master boot record (MBR) disks use the standard BIOS partition table. Basic disks can contain up to four primary partitions. If you want to create more than three partitions, the fourth partition is created as an extended partition. An extended partition is a container that can hold an unlimited number of logical drives. Dynamic disks can contain an unlimited number of dynamic volumes that function like the primary partitions used on basic disks. GUID partition table (GPT) disks use extensible firmware interface (EFI). One advantage of GPT disks is that you can have more than four partitions on each disk. To save selected partitions as disk image files with .img extension press the <B>Extract to folder</B> button above the resource list and select a folder as usually. You are allowed to explore the content of FAT and NTFS partitions double-clicking them using a mouse. Afterwards you can preview files and import images from the examined partition similar to archives and disk image files.</P>
<P><IMG SRC="https://mikegratsas.drivehq.com/guide/VirtualNtfs.jpg"></P>
