<h2>STM32F7 Discovery (STM32F746NGH6) (Naujo projekto paruošimas)</h2>

0. **Eclipse** einam į **File**->**New**->**C++ Project**
	0. Įrašom **Project name**
	0. **Project type** pasirenkam **Executable**->**Hello World ARM Cortex-M C/C++ Project** ir spaudžiam **Next >**
	0. Nustatom **Processor core: Cortex-M7**, **Clock (Hz): 8000000**, **Flash size (kB): 1024**, **RAM size (kB): 320** ir spaudžiam **Next >**
	0. **Vendor CMSIS name** įrašom **stm32f7xx** ir spaudžiam **Next >**, **Next >** ir **Finish**
0. Iš www.st.com/web/en/catalog/tools/PF261909 parsisiunčiam **STM32CubeF7** (stm32cubef7.zip) ir išpakuojam
0. Iš projekto pašalinam šiuos failus:
    * /src/main.cpp
    * /src/Timer.cpp
    * /include/Timer.h
    * /system/include/cmsis/stm32f7xx.h
    * /system/include/cmsis/system_stm32f7xx.h
    * /system/src/cmsis/system_stm32f7xx.c
    * /system/src/cmsis/vectors_stm32f7xx.c
0. Iš **STM32Cube_FW_F7_V1.3.0\Drivers\STM32F7xx_HAL_Driver\Src** tempiam visus failus į projekto **/system/src/stm32f7xx** ir iššokusiame **File Operation** lange pasirenkame **Copy files** ir spaudžiam **OK**
0. Iš **STM32Cube_FW_F7_V1.3.0\Drivers\STM32F7xx_HAL_Driver\Inc** taip pat tempiam visus failus į projekto **/system/include/stm32f7xx**
0. Iš **STM32Cube_FW_F7_V1.3.0\Drivers\CMSIS\Device\ST\STM32F7xx\Include** sukeliam failus į **/system/include/cmsis**
0. Kopijuojam **STM32Cube_FW_F7_V1.3.0\Drivers\CMSIS\Device\ST\STM32F7xx\Source\Templates\gcc\startup_stm32f746xx.s** failą į **/system/src/cmsis** ir pervadiname failą iš **.s** į **.S**
0. Kopijuojam **STM32Cube_FW_F7_V1.3.0\Drivers\CMSIS\Device\ST\STM32F7xx\Source\Templates\system_stm32f7xx.c** failą į **/system/src/cmsis**
0. Iš **STM32Cube_FW_F7_V1.3.0\Drivers\CMSIS\Include** kopijuojam (perrašom ant senų failų) visus failus į **/system/include/cmsis** 
0. **/system/include** ir **/system/src** sukuriam direktoriją **BSP**
0. Iš **STM32Cube_FW_F7_V1.3.0\Drivers\BSP\STM32746G-Discovery** kopijuojam visus **\*.h** failus į **/system/include/BSP**, o **\*.c** failus į **/system/src/BSP**
0. **STM32Cube_FW_F7_V1.3.0\Drivers\BSP\Components** direktoriją kopijuojam į **/system/include**
0. **STM32Cube_FW_F7_V1.3.0\Utilities** direktoriją kopijuojam į projektą ir po to pašalinam **/Utilities/Media** ir **/Utilities/PC_Software** direktorijas
0. Einam į meniu **Project**->**Properties**, į **C/C++ Build**->**Settings**, į **Tool Settings** skiltį, į **Cross ARM C Compiler**->**Preprocessor**, spaudžiam **Add..** prie **Defined symbols (-D)** ir pridedam **STM32F746xx** reikšmę
0. **STM32F746xx** reikšmę taip pat pridedame ir **Cross ARM GNU Assembler** bei **Cross ARM C++ Compiler** sekcijose
0. Einam į **Cross ARM C Compiler**->**Includes** sekciją ir prie **Include paths (-I)** pridedam **"../system/include/BSP"** ir **"../system/include/Components"** reikšmes ir spaudžiam **OK**
0. **/system/include/stm32f7xx/stm32f7xx_hal_conf_template.h** pervardiname į **/system/include/stm32f7xx/stm32f7xx_hal_conf.h**
0. Projekte atsidarome **ldscripts**->**mem.ld** ir pakeičiam eilutę **FLASH (rx) : ORIGIN = 0x00000000, LENGTH = 1024K** į **FLASH (rx) : ORIGIN = 0x08000000, LENGTH = 1024K**
0. Sukuriam **/src/main.c** failą:  
```c
#include "stm32f7xx_hal.h"
#include "stm32746g_discovery.h"

static void SystemClock_Config(void);

int main(void)
{
	/* STM32F7xx HAL library initialization */
	HAL_Init();

	/* Configure the system clock to 216 MHz */
	SystemClock_Config();


	/* Our main starts here */
	while(1) {

	}
}

/**
  * @brief  System Clock Configuration
  * @param  None
  * @retval None
  */
void SystemClock_Config(void)
{
  RCC_ClkInitTypeDef RCC_ClkInitStruct;
  RCC_OscInitTypeDef RCC_OscInitStruct;
  HAL_StatusTypeDef ret = HAL_OK;

  /* Enable HSE Oscillator and activate PLL with HSE as source */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
  RCC_OscInitStruct.HSEState = RCC_HSE_ON;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSE;
  RCC_OscInitStruct.PLL.PLLM = 25;
  RCC_OscInitStruct.PLL.PLLN = 400;
  RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV2;
  RCC_OscInitStruct.PLL.PLLQ = 8;

  ret = HAL_RCC_OscConfig(&RCC_OscInitStruct);
  if(ret != HAL_OK)
  {
    while(1) { ; }
  }

  /* Activate the OverDrive to reach the 200 MHz Frequency */
  ret = HAL_PWREx_EnableOverDrive();
  if(ret != HAL_OK)
  {
    while(1) { ; }
  }

  /* Select PLL as system clock source and configure the HCLK, PCLK1 and PCLK2 clocks dividers */
  RCC_ClkInitStruct.ClockType = (RCC_CLOCKTYPE_SYSCLK | RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2);
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV4;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV2;

  ret = HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_6);
  if(ret != HAL_OK)
  {
    while(1) { ; }
  }
}
```
0. Padarom **Build Project**
0. Prijungiam **STM32F7 Discovery** prie kompiuterio per USB (USB ST-LINK jungtis)
0. Einam į **Run**->**Debug Configurations...** ir sukuriam naują konfigūraciją pažymėję **GDB OpenOCD Debugging**
	0. **Main** skiltyje **C/C++ Application** spaudžiam ant **Search Project...** ir nurodom projekto **.elf** failą (.elf failas atsiranda tik po build)
	0. **Debugger** skiltyje **Executable** nurodom **${openocd_path}/${openocd_executable}**, o **Config options** įrašom konfigūraciją **-s "${openocd_path}/../scripts" -f "${openocd_path}/../scripts/board/stm32f7discovery.cfg"**
	0. Spaudžiam **Apply** ir **Debug** (pagamins .hex failą, įrašys .hex failą, paleis debuggerį ir sustos ties main() metodu)