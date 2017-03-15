# Connections
![Schematic](http://i161.photobucket.com/albums/t240/gammaf88/IMG_0574_zpspm8fpccq.png)

## Liquid Crystal Display
            (LCD -> Arduino)
               1 -> GND
               2 -> 5V
               3 -> Potentiometer_1 Signal Pin
               4 -> D2
               5 -> GND
               6 -> D3
        7,8,9,10 -> FLOATING
              11 -> D4
              12 -> D5
              13 -> D6
              14 -> D7
              15 -> 220 Ohm Resistor -> 5V
              16 -> GND

## MicroSD Adaptor
    (Adaptor -> Arduino)
          CS -> D10
         SCK -> D13
        MOSI -> D11
        MISO -> D12
         VCC -> 5V
         GND -> GND

## Other Connections
         Button (+) -> 5V
         Button (-) -> 10 kOhm Resistor -> GND
         Button (-) -> D9
        Pot 1,2 (+) -> 5V
        Pot 1,2 (-) -> GND
        Pot 2 (Sig) -> A0
        Arduino USB -> Computer
        Pot 2 (+) -> 100 uF capacitor -> Pot 2 (-) (OPTIONAL)

# Using the Project
Once all of the components have been connected as described above, the circuit is ready to go.  The capacitor is optional - it helps to smooth out character selection if the response from the potentiometer seems jittery or unstable.  Upload the code provided in this repository with the USB.  The USB connection can remain, to power the circuit or to provide serial communication to your monitor.  If the serial communication is unnecessary for your application, any 5V, Arduino-compatible power source can be used in its place.  Insert your MicroSD card into the adaptor before powering the circuit.

After the code has been uploaded and power has been provided, the LCD module should light up, briefly flash "Ready", and then display "File name:" in the top row and a character in the bottom row.  If none of these are visible, adjust the contrast by turning Potentiometer 1 until they are.

Rotate Potentiometer 2, and you should see the character displayed in the second row advance through the alphabet.  Press the button switch to confirm the character you currently have selected and advance the cursor to the next letter.  In its current configuration, lowercase letters a-z, "0", "1", "-",  and "_" are available to select.  The "<" character acts as a backspace, and the "E" acts as an enter and submits the line of text you have entered.

On confirming the "E" or reaching the character limit of 16, the Arduino will save your text and create a .txt file on the MicroSD with that name.  It will then reset all local values, and allow you to repeat the process with a new file.