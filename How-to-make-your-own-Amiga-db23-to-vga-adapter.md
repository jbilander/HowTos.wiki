How to make your own Amiga db23 to vga-adapter


***
     DB23 female socket (towards Amiga side)

      3  RED     -->   Analog Red (75 Ohm)
      4  GREEN   -->   Analog Green (75 Ohm)
      5  BLUE    -->   Analog Blue (75 Ohm)
     11  /HSYNC  -->   Horizontal Sync (47 Ohm)
     12  /VSYNC  -->   Vertical Sync (47 Ohm)
     16  GND     ---   Video Ground for RED Analog
     17  GND     ---   Video Ground for GREEN Analog
     18  GND     ---   Video Ground for BLUE Analog
     19  GND     ---   Video Ground for CHV SYNC
     20  GND     ---   Video Ground
     23  +5V     -->   +5 Volts DC (100 mA max)

<a href="images/howto_amiga_diy_vga_adapter/Amiga_A500_A600_A1200_db23_pinout.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_A500_A600_A1200_db23_pinout.jpg" width="465" height="436">
</a>

***
     DE15 female socket (HDD15).

      1  RED video
      2  GREEN video
      3  BLUE video
      5  GND Ground (HSync)
      6  GND RED_RTN Red return
      7  GND GREEN_RTN Green return
      8  GND BLUE_RTN  Blue return
     10  GND Ground (VSync)
     13  HSync Horizontal sync
     14  VSync Vertical sync

<a href="images/howto_amiga_diy_vga_adapter/300px-VGA_Port.png">
<img src="images/howto_amiga_diy_vga_adapter/300px-VGA_Port.png" width="300" height="147">
</a>

***

      DB23                                VGA HDD15

      Red    (Pin 3)  ------------------- Red        (Pin 1)
      Green  (Pin 4)  ------------------- Green      (Pin 2)
      Blue   (Pin 5)  ------------------- Blue       (Pin 3)
      GND R  (Pin 16) ------------------- GND Red    (Pin 6)
      GND G  (Pin 17) ------------------- GND Green  (Pin 7)
      GND B  (Pin 18) ------------------- GND Blue   (Pin 8)
      GND HV (Pin 19) ------------------- GND HVSync (Pin 5,10)
      GND    (Pin 20) ------------------- GND for inverter chip and 
                                          .01 uF decoupling cap
                          |\     |\
      HSync  (Pin 11) ----| >o---| >o---- HSync (Pin 13)
                          |/     |/

                          |\     |\
      VSync  (Pin 12) ----| >o---| >o---- VSync (Pin 14)
                          |/     |/

      +5V    (Pin 23) ------------------- Power supply for
                                          inverter or buffer chip.

***

Since db23 d-sub female connectors are very rare by now I will use a cheap db25 and cut it down to a 23 with a hacksaw.


***

Under construction...more to come here!
