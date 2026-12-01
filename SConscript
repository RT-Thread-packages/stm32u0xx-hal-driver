import os
from building import *

cwd = GetCurrentDir()
src = Split('''
    Src/stm32u0xx_hal.c
    Src/stm32u0xx_hal_cortex.c
    Src/stm32u0xx_hal_dma.c
    Src/stm32u0xx_hal_dma_ex.c
    Src/stm32u0xx_hal_flash.c
    Src/stm32u0xx_hal_flash_ex.c
    Src/stm32u0xx_hal_gpio.c
    Src/stm32u0xx_hal_pwr.c
    Src/stm32u0xx_hal_pwr_ex.c
    Src/stm32u0xx_hal_rcc.c
    Src/stm32u0xx_hal_rcc_ex.c
''')

if GetDepend('RT_USING_SERIAL'):
    src += ['Src/stm32u0xx_hal_uart.c', 'Src/stm32u0xx_hal_uart_ex.c']

path = [os.path.join(cwd, 'Inc'), os.path.join(cwd, 'Inc', 'Legacy')]
group = DefineGroup('STM32U0-HAL', src, depend=['PKG_USING_STM32U0_HAL_DRIVER'],
                    CPPPATH=path, CPPDEFINES=['USE_HAL_DRIVER'])

Return('group')
