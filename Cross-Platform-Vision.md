# General
We all want XCP-ng Console running on Linux/Mono/Unix.

# Problems

## ListViewItemCount
    Tool /usr/lib/mono/4.5/resgen.exe execution started with arguments: /useSourcePath /compile
    "Dialogs/ConfirmVMDeleteDialog.resx,obj/Debug/XenAdmin.Dialogs.ConfirmVMDeleteDialog.resources" 
    /usr/lib/mono/xbuild/14.0/bin/Microsoft.Common.targets:
    error : Tool exited with code: 1. Output: Error: Exception has been thrown by the target of an invocation.
    Inner exception: Member 'ListViewItemCount' was not found.
* possible Mono bug: https://bugzilla.xamarin.com/show_bug.cgi?id=40237

**Workaround**

Delete `XenAdmin\Dialogs\ConfirmVMDeleteDialog.cs` and subfiles from project, comment referencing code

**Solution**

TBD

