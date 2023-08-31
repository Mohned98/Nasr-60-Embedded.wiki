# How to install AVR tools
## Download Eclipse SDK for AVR
1. You can download it form (https://drive.google.com/file/d/1EmNn5Sn_PP9bJq_cipVqlF5BOG29Qcl_/view?usp=sharing).
2. After downloading you shall unzip the folder and put it on any directory you'd prefer.
3. You won't need to setup Eclipse as it is a preinstalled version. You can find the eclipse exe in the SDK_Win_64 folder where you can run it.
   > You can make a shortcut to it or pin it in the taskbar so you can access it easily.
4. Open Eclipse exe from the previous step and make a folder for your workspace where you will create all your future projects and then configure it as your default workspace.

![Screenshot 2023-08-31 040722](https://github.com/Mohned98/Nasr-60-Embedded/assets/36314326/b46f14aa-f83b-4dd0-8916-38e69e1677e4)

5. After Eclipse is launched you need to make some configurations before you can make a project. Open window -> _Preferences -> AVR -> Paths_ and modify each path by clicking on it and then clicking the edit button with the paths explained in the following image.
   > The path depends on the place where you put the folder in step 2 (try that the path not to include any spaces)


![Screenshot 2023-08-31 034327](https://github.com/Mohned98/Nasr-60-Embedded/assets/36314326/96cc0470-06cc-4d31-8026-3b2a5cfc5d87)

6- At the same window open AVRDude tab (_window -> Preferences -> AVR -> AVRDude_) and click Add

First, write `USBASP` in the configuration name field. Second, choose USBasp from the list, and finally, write `usb` in the other options.
You can now save it and it will be added as illustrated in the following image

![Screenshot 2023-08-31 034447](https://github.com/Mohned98/Nasr-60-Embedded/assets/36314326/95d3f06b-a95c-42d5-814c-7e6be1cf7f39)


![Screenshot 2023-08-31 034508](https://github.com/Mohned98/Nasr-60-Embedded/assets/36314326/7e253868-8752-46e0-ad12-4ba29becfe22)

7. You are now ready to create a project. Create a C project as you were doing before and select `AVR Cross Target Application` with `AVR-GCC` Toolchain then click next until the last page where you need to choose your `MCU TYPE` We are going to use `ATmega32` and for `MCU Frequency` we will start with `8000000`

8. Right-click on the project folder you have just created in the project explorer window and choose properties.
You need to ensure that all previous configurations are working

![Screenshot 2023-08-31 034739](https://github.com/Mohned98/Nasr-60-Embedded/assets/36314326/80c1ee95-2b54-4bc5-98a1-47e48dbdd024)
![Screenshot 2023-08-31 034832](https://github.com/Mohned98/Nasr-60-Embedded/assets/36314326/975b836b-0fdc-4769-922a-f276d5762eaa)

We will need the compiler to generate the hex file so we can flash it (The default is elf only) by checking the option for hex file generation.
   > Ensure you save and apply any configurations you make before closing the window  

![Screenshot 2023-08-31 045100](https://github.com/Mohned98/Nasr-60-Embedded/assets/36314326/1dd396a2-e851-4204-8f26-2d2a446235a3)

## Install AVR Drivers
The last step you need to install a driver so your laptop can recognize the AVR microcontroller when connecting it which you can download from (https://drive.google.com/file/d/12y2cAc0pnY1sOSXiQs1fb1wh6Id2_Vpx/view?usp=drive_link) then select `libusb-win32` and click install

![Screenshot 2023-08-31 050256](https://github.com/Mohned98/Nasr-60-Embedded/assets/36314326/ec09e372-15ca-4285-a98d-842930447e38)


***
# Testing AVR environment
1. Create your main.c
2. We will test the kit with this sample code which blinks the LED2

```
#include <avr/io.h>
#include <util/delay.h>

int main(void) {
	DDRD |= _BV(PD3);
	while (1) {
		PORTD |= _BV(PD3);
		_delay_ms(1000);

		PORTD &= ~_BV(PD3);
		_delay_ms(1000);

	}
	return 0;
}

```
3. Build the project (ctrl+B) then flash it using the `Upload Project to target device` button or AVR drop list