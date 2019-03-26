### How to split and get both RGBHV and RGBS video output from your Amiga simultanously

Here's a little mod that I did to split the Amiga's 15 kHz video signal and have both RGBHV and RGBS output simultaneously (duplicate signals).

I use a simple RGB->VGA adapter to my Benq BL912 Monitor. 

<a href="images/howto_amiga_split_video/RGB_to_Vga_adapter_pic2.jpg">
<img src="images/howto_amiga_split_video/RGB_to_Vga_adapter_pic2.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_split_video/RGB_to_Vga_adapter_pic3.jpg">
<img src="images/howto_amiga_split_video/RGB_to_Vga_adapter_pic3.jpg" width="202" height="151">
</a>

It uses 15kHz RGBHV from the Amiga and it works great but flickers a lot in PAL High Res laced mode. For simple wb stuff I sometimes want to run this 640x512 interlaced resolution to get more space on the desktop, so I got the cheap scart->hdmi converter that you'll probably seen before. 

<a href="images/howto_amiga_split_video/Scart_to_hdmi_converter.jpg">
<img src="images/howto_amiga_split_video/Scart_to_hdmi_converter.jpg" width="151" height="202">
</a>

It does the de-interlacing job well enough for me, no flicker, but it's a bit of a hassle having to plug/unplug the db23's every time you want to switch between wb and games, demos etc, so I decided to do some research on a video splitter solution, optimal would be to have both RGBHV (through d-sub hd15) and RGBS (through Scart) output at the same time, the Benq monitor has both vga and dvi inputs so both the vga-cable and the cheap scart hd converter can be plugged in at the same time and the input source can then be toggled through the monitor buttons.

I found this Ugreen VGA Male to 2 Female Video Splitter, on Amazon, that can be powered either from hd15 pin 9 or via micro-usb (typically through a +5V phone charger) and it supports DDC on vga out 1. I got curious and thought maybe I can pass csync in on pin 12 from the Amiga pin 10 and then power it with +5V from Amiga pin 23. If the Ugreen splitter would pass csync on then I can make a custom d-sub hd15 to Scart cable that carries RGBS.

<a href="images/howto_amiga_split_video/Ugreen_video_splitter_pic1.jpg">
<img src="images/howto_amiga_split_video/Ugreen_video_splitter_pic1.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_split_video/Ugreen_vga_splitter_spec.jpg">
<img src="images/howto_amiga_split_video/Ugreen_vga_splitter_spec.jpg" width="202" height="151">
</a>

Let's mod the RGB->Vga adapter a little :)

I used a simple 22 awg wire here, yellow for csync and red for power, and took some inner cable shielding from a vga cable that i butchered and fitted some shrink-tube on the same length. Then soldered it in between pin 10 and 12. And the same for power between pin 23 and 9.

<a href="images/howto_amiga_split_video/RGB_to_Vga_adapter_pic4.jpg">
<img src="images/howto_amiga_split_video/RGB_to_Vga_adapter_pic4.jpg" width="151" height="202">
</a>
<a href="images/howto_amiga_split_video/RGB_to_Vga_adapter_pic5.jpg">
<img src="images/howto_amiga_split_video/RGB_to_Vga_adapter_pic5.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_split_video/RGB_to_Vga_adapter_pic6.jpg">
<img src="images/howto_amiga_split_video/RGB_to_Vga_adapter_pic6.jpg" width="151" height="202">
</a>
<a href="images/howto_amiga_split_video/RGB_to_Vga_adapter_pic7.jpg">
<img src="images/howto_amiga_split_video/RGB_to_Vga_adapter_pic7.jpg" width="151" height="202">
</a>




