# Windows Developer Mode:

Some external tools such as Hugging Face may require that [Developer Mode](https://learn.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development) be enabled in Microsoft Windows. See the information on the Hugging Face [Windows Limitations](https://huggingface.co/docs/huggingface_hub/installation).  At the time of this writing (2/07/2023), one way to enable Developer Mode is through the [Windows Control Panel](https://support.microsoft.com/en-us/windows/where-is-control-panel-aef7065f-a9ec-1ba9-8cab-79b2b83bdda5), also known as the Settings Panel.<br>
1. <B>Open</B> the <span style="color:gray">Settings Panel</span>.<br>
2. <B>Select</B> <span style="color:gray">Update & Security</span>.<br>
3. <B>Select</B> <span style="color:gray">For developers</span> on the left.<br>
4. <B>Enable</B> <span style="color:gray">Developer Mode</span>.<br>
<br>
Developer Mode should now be enabled.<br>

# Initialization of annotator class "org.apache.ctakes.pbj.ae.ArtemisStarter" failed:

The path to your broker is probably incorrect. <br/>
or if you are running mac, make sure not to include "C:\" before your path as that might mess it up as well.