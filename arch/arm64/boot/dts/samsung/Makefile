# SPDX-License-Identifier: GPL-2.0

dtb-$(CONFIG_MACH_STARQLTE_SINGLE) += starqlte/sdm845-sec-starqlte-r14.dtb

dtb-$(CONFIG_MACH_STARQLTE_KDI) += starqlte/sdm845-sec-starqlte-jpn-r14.dtb

dtb-$(CONFIG_MACH_STARQLTE_CHNZC) += starqlte/sdm845-sec-starqlte-chn-r14.dtb \
	starqlte/sdm845-sec-starqlte-chn-r14_v2.1.dtb

ifeq ($(CONFIG_ARM64),y)
always          := $(dtb-y)
subdir-y        := $(dts-dirs)
else
targets += dtbs
targets += $(addprefix ../, $(dtb-y))

$(obj)/../%.dtb: $(src)/%.dts FORCE
        $(call if_changed_dep,dtc)

dtbs: $(addprefix $(obj)/../,$(dtb-y))
endif
clean-files := *.dtb *.reverse.dts
