## 1、移植步骤
1. 首先，在裸机工程中创建文件夹（FreeRTOS->portable以及FreeRTOS->source）
2. 其次，将源码中的七个c文件复制到FreeRTOS->source文件夹中，将源码->portable->ARM-CM3中的两个c文件复制到FreeRTOS->portable
	![[Pasted image 20250317150828.png]]
3. 第三，将源码文件中的include文件夹复制到FreeRTOS文件夹下，与portable和source文件夹同级
4. 第四，在源码文件中的demo中找到对应内核版本的demo文件，将其中的FreeRTOSconfig.h文件复制到USER文件夹下（按自己习惯）
5. 第五，FreeRTOSConfig.h中添加如下3个配置
	```c
	#define xPortPendSVHandler  PendSV_Handler
	#define vPortSVCHandler     SVC_Handler
	#define INCLUDE_xTaskGetSchedulerState   1
	```
6. 最后，修改裸机工程中的stm32f1xx_it.c文件
	- 引入头文件，顺序严格按照下方顺序
	```c
	#include "FreeRTOS.h"
	#include "task.h"
	```
	- 注释掉两个函数
	```c
	void SVC_Handler(void)
	void PendSV_Handler(void)
	```
	- 添加SysTick时钟中断服务函数
	```c
	extern void xPortSysTickHandler(void);
	
	void SysTick_Handler(void)
	{
	    if (xTaskGetSchedulerState() != taskSCHEDULER_NOT_STARTED) 
	    {
	        xPortSysTickHandler();
	    }
	}
	```
	之后就是在keil中进行一系列的配置，包括头文件路径、添加组等
	为了保险起见，可以考虑在SYS选择HAL时钟源的时候换成其他的，并且中断优先级设为较高

注意：第五步如果直接复制可能需要注意Tab格式

## 2、数据类型
- `TickType_t`：`configUSE_16_BIT_TICKS` 设置为非零 (true) ，则将 `TickType_t` 定义为无符号的 16 位类型。如果 `configUSE_16_BIT_TICKS` 设置为零（假），则将 `TickType_t` 定义为无符号的 32 位类型。
- `BaseType_t`：在 32 位架构上，`BaseType_t` 会被定义为 32 位类型。在 16 位架构上，`BaseType_t` 会被定义为 16 位类型。是有符号的.
- `UBaseType_t`：无符号的`BaseType_t`
- `StackType_t`：意指架构用于存储堆栈项目的 类型。通常是 16 位架构上的 16 位类型和 32 位架构上的 32 位类型，但也有例外情况。**供 FreeRTOS 内部使用**。