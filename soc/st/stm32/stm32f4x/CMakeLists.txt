# SPDX-License-Identifier: Apache-2.0

zephyr_include_directories(${ZEPHYR_BASE}/drivers)
zephyr_sources(
  soc.c
  )

zephyr_include_directories(.)

set(SOC_LINKER_SCRIPT ${ZEPHYR_BASE}/include/zephyr/arch/arm/cortex_m/scripts/linker.ld CACHE INTERNAL "")

zephyr_sources_ifdef(CONFIG_PM
  power.c
  )
zephyr_sources_ifdef(CONFIG_POWEROFF poweroff.c)

# Bridge for STM32F411xC (256 KB flash) variant.
# The STM32Cube HAL for F4 reuses the STM32F411xE define (and 8-sector layout)
# for both C and E parts. Force the E define so the HAL header is accepted,
# and override FLASH_SECTOR_TOTAL so the Zephyr flash driver selects the
# correct 6-sector layout (matching the actual 256 KB hardware).
if(CONFIG_SOC_STM32F411XC)
  zephyr_compile_definitions(-DSTM32F411xE -DFLASH_SECTOR_TOTAL=6)
endif()
