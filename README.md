# Newton's Cloister

A free delay and reverb plugin built on room acoustics. Add walls to a brick cloister one at a time and hear slapback, flutter, comb filtering and reverb grow out of the geometry.

- **Download:** [latest release](https://github.com/cpkin/newtons-cloister/releases/latest)
- **Try it in your browser:** [fv1tool.com/NewtonsCloister](https://fv1tool.com/NewtonsCloister/)
- **Manual:** [how to use it](MANUAL.md)
- **Feedback and bug reports:** [open an issue](https://github.com/cpkin/newtons-cloister/issues/new/choose)

This repository holds the downloads, install instructions and feedback for Newton's Cloister. The plugin's source code is not public.

## Requirements

| | Mac | Windows |
| --- | --- | --- |
| Format | VST3 | VST3 |
| System | macOS 12 or later, Apple silicon or Intel | Windows 10 or 11, 64-bit |
| Status | Made for Ableton Live | Untested: feedback very welcome |

Other VST3 hosts should work but haven't been tested.

## Install on a Mac

1. Download `NewtonsCloister-mac.zip` from the [latest release](https://github.com/cpkin/newtons-cloister/releases/latest) and open it. You'll get a folder containing `NewtonsCloister.vst3`.
2. In Finder choose **Go > Go to Folder**, paste `~/Library/Audio/Plug-Ins/VST3` and press Return. If Finder says the folder doesn't exist, create a folder named `VST3` inside `~/Library/Audio/Plug-Ins`.
3. Drag `NewtonsCloister.vst3` into that folder.
4. Newton's Cloister isn't signed by Apple, so macOS blocks it the first time. Open **Terminal** (in Applications > Utilities) and paste this line, then press Return:

   ```
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/NewtonsCloister.vst3
   ```

   The line removes the "downloaded from the internet" flag from the plugin, which is what macOS checks before blocking it. It prints nothing when it works.
5. In Ableton Live open **Settings > Plug-Ins** (called Preferences in older versions), turn on **Use VST3 Plug-In System Folders** and click **Rescan**.
6. Newton's Cloister appears under **Plug-Ins > VST3**.

### If it still doesn't show up

- Check the file sits directly in `~/Library/Audio/Plug-Ins/VST3`, not inside another folder.
- Run the Terminal line from step 4 again, then rescan in Live.
- If macOS shows a warning that Apple can't check it, open **System Settings > Privacy & Security**, scroll down and click **Open Anyway**, then restart Live.

## Install on Windows

The Windows version is untested so far. If you try it, please [tell me how it went](https://github.com/cpkin/newtons-cloister/issues/new/choose), whether it works or not.

1. Download `NewtonsCloister-windows.zip` from the [latest release](https://github.com/cpkin/newtons-cloister/releases/latest).
2. Right-click the zip, choose **Properties**, tick **Unblock** if it's shown, then click **OK**.
3. Extract the zip and copy `NewtonsCloister.vst3` into `C:\Program Files\Common Files\VST3`.
4. In Ableton Live open **Settings > Plug-Ins**, turn on **Use VST3 Plug-In System Folders** and click **Rescan**.

The plugin window uses Microsoft Edge WebView2, which comes with Windows 10 and 11. If the window stays blank, install the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

## Uninstall

Delete `NewtonsCloister.vst3` from the folder you copied it into and rescan in your DAW.

## The name

Isaac Newton estimated the speed of sound by timing echoes in a cloister at Trinity College, Cambridge; tradition places it in the north cloister of Nevile’s Court. He reported the result in the Principia (1687) and later adjusted his figures. The Institute of Physics [tells the story and checks it](https://spark.iop.org/newtons-experimental-fudges).

## Terms

Free to use, including in music you sell. Please don't resell it or host the download anywhere else; link here or to [fv1tool.com/NewtonsCloister](https://fv1tool.com/NewtonsCloister/) instead. No warranty. If you like it, take me out for a coffee. [Full terms](LICENSE.md).

Made by Clay Pipkin.
