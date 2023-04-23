**Q:** Can you make SupernoteDesktopClient for macOS ?  
**A:** It maybe possible in the future to create multi-platform application that runs on Windows/macOS by using [[.NET MAUI|https://dotnet.microsoft.com/en-us/apps/maui]]

**Q:** Can you connect SupernoteDesktopClient to a Supernote device over WIFI ?  
**A:** Not at this time. As of now Supernote can only be accessed when connected to a desktop computer by using an USB cable. There is a new feature coming in **Chauvet 2.8.23** - WIFI File transfer, will investigate once it is released.

**Q:** Can the application backup digests ?  
**A:** SupernoteDesktopClient can only backup files you see in `Document/Export/MyStyle/Note` and `Screenshot` folders of your Supernote device. The digests to my knowledge are stored in an internal digest database. A workaround is to export the digests thru Supernote device to `Export` folder before synchronizing with SupernoteDesktopClient.