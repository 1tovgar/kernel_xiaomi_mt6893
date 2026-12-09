#
# Copyright (C) 2015 MediaTek Inc.
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License version 2 as
# published by the Free Software Foundation.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
# GNU General Public License for more details.
#

UNQUOTE_CONFIG_MTK_GPU_VERSION = $(subst ",,$(CONFIG_MTK_GPU_VERSION))
ifneq ($(UNQUOTE_CONFIG_MTK_GPU_VERSION),)
MTK_GPU_VERSION = $(UNQUOTE_CONFIG_MTK_GPU_VERSION)
endif

GPU_DRV_VER := $(word 3,$(MTK_GPU_VERSION))
$(info *MTK_GPU_VERSION 3 = $(GPU_DRV_VER))

# Select the Mali Avalon driver version from CONFIG_MTK_GPU_VERSION
# (e.g. "mali avalon r49p1" -> mali-r49p1). Default to r49p1 when unset.
ifneq ($(GPU_DRV_VER),)
    obj-y += mali-$(GPU_DRV_VER)/drivers/gpu/arm/midgard/
else
    obj-y += mali-r49p1/drivers/gpu/arm/midgard/
endif