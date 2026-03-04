# SPDX-License-Identifier: GPL-2.0
#

obj-y	+= knox/

# BTS
obj-$(CONFIG_EXYNOS_BTS)      += bts/

# Dev-Ril-Bridge driver
obj-y += drb/

# mcps module.
obj-$(CONFIG_MCPS)		        += mcps/

# MUIC
obj-y += muic/common/

obj-y += hall/

# STI
obj-y += sti/abc/

# vibrator
obj-y += vibrator/common/
obj-y += vibrator/maxim/

# uH
obj-$(CONFIG_UH)		          += uh/

# vision drivers
obj-$(CONFIG_VISION_SUPPORT)	+= vision/

# SPU signature verify
obj-$(CONFIG_SPU_VERIFY)      += spu_verify/

# Mobicore driver
obj-$(CONFIG_TRUSTONIC_TEE)	  += gud/

# optics
obj-y += optics/

# kq
obj-y += kq/nad/
obj-y += kq/balancer/

# security
obj-y += security/icdrv/

obj-y += security/five_tee_driver/

obj-y += security/tzic/

# kperfmon
obj-y += kperfmon/

# Sensor
obj-$(CONFIG_SENSORS)		      += sensors/

obj-y += sensorhub/brcm/

obj-y += sensorhub/brcm/bbdpl/

obj-y += sensors_lego/

# TEEGRIS kernel driver
ccflags-y += -I$(srctree)/drivers/platform/exynos/tzdev/include
obj-y += tzdev/

obj-$(CONFIG_SAMSUNG_TUI)	+= tui/
