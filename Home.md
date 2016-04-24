tinydrm aims to be a DRM version of [drivers/staging/fbtft](http://lxr.free-electrons.com/source/drivers/staging/fbtft/).  
It will live in [drivers/gpu/drm](http://lxr.free-electrons.com/source/drivers/gpu/drm/)/tinydrm and have fbdev support.

No new fbdev drivers are accepted so [fbtft](https://github.com/notro/fbtft/wiki/Development) is a dead end.

This repo is really just a backup of my development repo, so not much use to anybody else.

Progress: [issue #2](https://github.com/notro/tinydrm/issues/2)

**How do I test tinydrm even though it's not finished?**

Only one display is supported so far: [Adafruit PiTFT 2.8"](https://www.adafruit.com/products/1601)

Apply the latest patchset from [issue #2](https://github.com/notro/tinydrm/issues/2). It will only apply cleanly on 4.6.

Enable the following kernel config options:
```
CONFIG_DRM
CONFIG_DRM_TINYDRM
CONFIG_TINYDRM_ADAFRUIT_TFT
```

This is the Device Tree overlay I use with Raspberry Pi:
```
/*
 * Device Tree overlay for pitft by Adafruit
 *
 */

/dts-v1/;
/plugin/;

/ {
	compatible = "brcm,bcm2708";

	fragment@0 {
		target = <&spi0>;
		__overlay__ {
			status = "okay";

			spidev@0{
				status = "disabled";
			};

			spidev@1{
				status = "disabled";
			};
		};
	};

	fragment@1 {
		target = <&gpio>;
		__overlay__ {
			pitft_pins: pitft_pins {
				brcm,pins = <24 25>;
				brcm,function = <0 1>; /* in out */
				brcm,pull = <2 0>; /* pullup none */
			};
		};
	};

	fragment@2 {
		target = <&spi0>;
		__overlay__ {
			/* needed to avoid dtc warning */
			#address-cells = <1>;
			#size-cells = <0>;

			pitft: pitft@0{
				compatible = "adafruit,pitft1601", "adafruit,tft1601";
				reg = <0>;
				pinctrl-names = "default";
				pinctrl-0 = <&pitft_pins>;

				spi-max-frequency = <32000000>;
				rotation = <0>;
				dc-gpios = <&gpio 25 0>;
				backlight = <&backlight>;
			};

			pitft_ts@1 {
				#address-cells = <1>;
				#size-cells = <0>;
				compatible = "st,stmpe610";
				reg = <1>;

				spi-max-frequency = <500000>;
				irq-gpio = <&gpio 24 0x2>; /* IRQF_TRIGGER_FALLING */
				interrupts = <24 2>; /* high-to-low edge triggered */
				interrupt-parent = <&gpio>;
				interrupt-controller;

				stmpe_touchscreen {
					compatible = "st,stmpe-ts";
					st,sample-time = <4>;
					st,mod-12b = <1>;
					st,ref-sel = <0>;
					st,adc-freq = <2>;
					st,ave-ctrl = <3>;
					st,touch-det-delay = <4>;
					st,settling = <2>;
					st,fraction-z = <7>;
					st,i-drive = <0>;
				};

				stmpe_gpio: stmpe_gpio {
					#gpio-cells = <2>;
					compatible = "st,stmpe-gpio";
					/*
					 * only GPIO2 is wired/available
					 * and it is wired to the backlight
					 */
					st,norequest-mask = <0x7b>;
				};
			};
		};
	};

	fragment@3 {
		target-path = "/soc";
		__overlay__ {
			backlight: backlight {
				compatible = "gpio-backlight";
				gpios = <&stmpe_gpio 2 0>;
			};
		};
	};

	__overrides__ {
		speed =   <&pitft>,"spi-max-frequency:0";
		rotation =  <&pitft>,"rotation:0";
	};
};

```
