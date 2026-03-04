obj-$(CONFIG_SEC_INPUT_BOOSTER)	+= input_booster_lkm.o
ifdef CONFIG_SEC_INPUT_BOOSTER_MODE
	input_booster_lkm-$(CONFIG_SEC_INPUT_BOOSTER)	+= evdev_booster.o input_booster_mode.o
else
	input_booster_lkm-$(CONFIG_SEC_INPUT_BOOSTER)	+= evdev_booster.o input_booster.o
endif

input_booster_lkm-$(CONFIG_SEC_INPUT_BOOSTER_SLSI)	+= input_booster_lsi.o
