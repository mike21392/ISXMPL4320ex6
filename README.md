# STM32 Modbus RTU Master example with the IS4320: read a Holding Register

This STM32CubeIDE project for the Nucleo-C071RB reads one Holding Register from a Modbus Slave with the [IS4320](https://www.inacks.com/is4320), an I2C Modbus RTU Master chip. It reads Holding Register 0 with Function Code 3 every second, and prints its value on the Virtual COM Port of the ST-LINK.

No INACKS library is needed, only the standard HAL I2C functions: `HAL_I2C_Mem_Read()` and `HAL_I2C_Mem_Write()`.

---

## How It Works

The STM32 writes and reads a few I2C registers of the IS4320. The IS4320 does the Modbus RTU part: it builds the frame, sends it to the Modbus Slave, waits for the Response and checks it.

At the start, the example sets the baud rate, the parity and the stop bits. Then it repeats these steps:

1. **Write the Request:** the Slave address, the Function Code, the first register and the quantity.
2. **Execute the Request:** write 1 to `REQ_EXECUTE`.
3. **Wait for the Response:** read `RES_STATUS`. The IS4320 holds this I2C read (clock stretching) until the Response arrives or the timeout ends. The timeout of the HAL function must be longer: the example uses 2000 ms.
4. **Read the result:** 2 means that the Modbus Slave received the Request and answered.
5. **Read the data** from `RES_DATA1`.

---

## Hardware Setup

- **[Nucleo-C071RB](https://www.st.com/en/evaluation-tools/nucleo-c071rb.html)**, the evaluation board of ST with the STM32C071RBT6 microcontroller
- **[Kappa4320Ard](https://www.inacks.com/kappa4320ard)**, the evaluation board of the IS4320. It is an Arduino shield with an RS485 interface and plugs directly into the Arduino headers of the Nucleo board.
- **A Modbus RTU Slave** on RS485. It can be a real device, or a PC with a USB to RS485 adapter and the [pyModSlave](https://sourceforge.net/projects/pymodslave/) software.

Jumpers of the Kappa4320Ard for the Nucleo board:

- **I2C Speed Selector:** 100 kHz
- **I2C Pullup Voltage:** 3V3

Set the jumpers before you power the board. Connect the Modbus Slave to one of the two RJ45 connectors: pin 5 is A, pin 4 is B and pin 8 is Common. Leave pin 7 unconnected, because it goes to the Vin pin of the Nucleo board. These connectors are for RS485 only, do not connect them to an Ethernet network.

---

## How to Test It

1. Configure the Modbus Slave with these values:

   | Setting | Value |
   |---|---|
   | Slave Address | 1 |
   | Baud Rate | 19200 |
   | Parity | Even |
   | Stop Bits | 1 |

   In pyModSlave, also set **Start Addr** to 0 in the Holding Registers table.

2. Download the file `ISXMPL4320ex6-IS4320 I2C Modbus RTU Master example on STM32.zip` from this repository. If you use the **Download ZIP** button of GitHub, this file is inside the downloaded one.
3. In STM32CubeIDE, open **File**, **Import**, **General**, **Existing Projects into Workspace**, choose **Select archive file** and select it.
4. Build the project and run it on the Nucleo board.
5. Open the Virtual COM Port of the Nucleo board with a serial terminal, such as [CoolTerm](https://freeware.the-meiers.org/), at 115200 baud, 8 data bits, no parity and 1 stop bit. If Holding Register 0 of the Slave is 1234, the example prints this every second:

   ```
   Holding Register 0 content = 1234
   ```

If something is wrong, the example prints the reason. For example, `Timeout, the slave did not answer.` means that no Response arrived: check the wiring and the settings of the Slave. `Unknown Error` can mean that the Nucleo board cannot communicate with the IS4320: check the two jumpers and that the shield is well plugged in.

---

## The Code

This is the part of `main.c` that uses the IS4320. The rest of the project is the standard code of STM32CubeMX.

```c
#include <stdio.h>

// IS4320 Memory Map Addresses:
#define CFG_MBBDR       0
#define CFG_MBPAR       1
#define CFG_MBSTP       2
#define REQ_EXECUTE     6
#define REQ_SLAVE       7
#define REQ_FC          8
#define REQ_STARTING    9
#define REQ_QTY         10
#define RES_STATUS      138
#define RES_DATA1       139

/**
 * @brief   Reads a single register from the IS4320 memory map.
 * @param   registerAddressToRead: Address in the IS4320 memory map to be read.
 * @retval  Value stored at the registerAddressToRead register address.
 */
uint16_t readIS4320Register(uint16_t registerAddressToRead) {
    uint8_t IS4320_I2C_Chip_Address; // This variable stores the I2C chip address of the IS4320.
    IS4320_I2C_Chip_Address = 0x14; // The IS4320's I2C address is 0x14.
    // The STM32 HAL I2C library requires the I2C address to be shifted left by one bit.
    // Let's shift the IS4320 I2C address accordingly:
    IS4320_I2C_Chip_Address = IS4320_I2C_Chip_Address << 1;

    // The following array will store the read data.
    // Since each register of the IS4320 is 16 bits long, reading one register requires reading 2 bytes.
    uint8_t readResultArray[2] = {0, 0};

    // This variable will contain the final result:
    uint16_t readResult;

    /*
     * This is the HAL function to read from an I2C memory device. The IS4320 is designed to operate as an I2C memory.
     *
     * HAL_I2C_Mem_Read parameters explained:
     * 1. &hi2c1: This is the name of the I2C that you're using. You set this in the CubeMX. Don't forget the '&'.
     * 2. IS4320_I2C_Chip_Address: The I2C address of the IS4320 (must be left-shifted).
     * 3. registerAddressToRead: The register address to read from the IS4320.
     * 4. I2C_MEMADD_SIZE_16BIT: You must indicate the memory addressing size. The IS4320 memory addressing is 16-bits.
     *    This keyword is an internal constant of HAL libraries. Just write it.
     * 5. readResultArray: An 8-bit array where the HAL stores the read data.
     * 6. 2: The number of bytes to read. Since one register is 16 bits, we need to read 2 bytes.
     * 7. 2000: Timeout in milliseconds. IMPORTANT, this timeout must be higher than the timeout specified in CFG_MB_TIMEOUT.
     *    2000 is a good default value.
     */
    HAL_I2C_Mem_Read(&hi2c1, IS4320_I2C_Chip_Address, registerAddressToRead, I2C_MEMADD_SIZE_16BIT, readResultArray, 2, 2000);

    // Combine two bytes into a 16-bit result:
    readResult = readResultArray[0];
    readResult = readResult << 8;
    readResult = readResult | readResultArray[1];

    return readResult;
}

/**
 * @brief   Writes a single register of the IS4320 memory map.
 * @param   registerAddressToWrite: Address in the IS4320 memory map to be written.
 * @param   value: Value to write.
 */
void writeIS4320Register(uint16_t registerAddressToWrite, uint16_t value) {
    uint8_t IS4320_I2C_Chip_Address;  // I2C address of IS4320 chip (7-bit).
    IS4320_I2C_Chip_Address = 0x14; // IS4320 I2C address is 0x14 (7-bit).
    // STM32 HAL expects 8-bit address, so shift left by 1:
    IS4320_I2C_Chip_Address = IS4320_I2C_Chip_Address << 1;

    // The HAL library to write I2C memories needs the data to be in a uint8_t array.
    // So, let's put our uint16_t data into a 2-byte uint8_t array.
    uint8_t writeValuesArray[2];
    writeValuesArray[0] = (uint8_t) (value >> 8);
    writeValuesArray[1] = (uint8_t) value;

    /*
     * This is the HAL function to write to an I2C memory device. To be simple and easy to use, the IS4320 is designed to operate as an I2C memory.
     *
     * HAL_I2C_Mem_Write parameters explained:
     * 1. &hi2c1: This is the name of the I2C that you're using. You set this in the CubeMX. Don't forget the '&'.
     * 2. IS4320_I2C_Chip_Address: The I2C address of the IS4320 (must be left-shifted).
     * 3. registerAddressToWrite: The register address of the IS4320 we want to write to.
     * 4. I2C_MEMADD_SIZE_16BIT: You must indicate the memory addressing size. The IS4320 memory addressing is 16-bits.
     * This keyword is an internal constant of HAL libraries. Just write it.
     * 5. writeValuesArray: An 8-bit array where we store the data to be written by the HAL function.
     * 6. 2: The number of bytes to write. Since one register is 16 bits, we need to write 2 bytes.
     * 7. 2000: Timeout in milliseconds. IMPORTANT, this timeout must be higher than the timeout specified in CFG_MB_TIMEOUT.
     *    2000 is a good default value.
     */
    HAL_I2C_Mem_Write(&hi2c1, IS4320_I2C_Chip_Address, registerAddressToWrite, I2C_MEMADD_SIZE_16BIT, writeValuesArray, 2, 2000);
}

// This function is required to make printf work over the Serial port.
// It is never called directly in the code — printf internally uses it
int _write(int file, char *ptr, int len) {
    HAL_UART_Transmit(&huart2, (uint8_t*)ptr, len, HAL_MAX_DELAY);
    return len;
}

int main(void) {
    // Initialization generated by STM32CubeMX. The I2C must be initialized before the first use of the IS4320:
    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();
    MX_I2C1_Init();
    MX_USART2_UART_Init();

    // Give the IS4320 time to start after power-on:
    HAL_Delay(100);

    /* First, configure the Modbus communication parameters
     * to match the slave characteristics.
     * This only needs to be done once before communicating
     * with a Modbus device that has a different configuration. */

    // Set baud rate to 19200:
    uint16_t baudRate = 113;
    writeIS4320Register(CFG_MBBDR, baudRate);

    // Set parity to Even:
    uint16_t parityBit = 122;
    writeIS4320Register(CFG_MBPAR, parityBit);

    // Set stop bits to 1:
    uint16_t stopBits = 131;
    writeIS4320Register(CFG_MBSTP, stopBits);

    while (1) {
        /* Example: Read Holding Register 0 and print its value
         * to the PC via the Serial port */

        // Set the Modbus Slave ID:
        uint16_t modbusSlaveId = 1;
        writeIS4320Register(REQ_SLAVE, modbusSlaveId);

        // Set the Function Code. For reading Holding Registers, use FC = 3:
        uint16_t functionCode = 3;
        writeIS4320Register(REQ_FC, functionCode);

        // Set the Starting Register address. Here we want to read Holding Register 0:
        uint16_t startingRegister = 0;
        writeIS4320Register(REQ_STARTING, startingRegister);

        // Set the number of Holding Registers to read (minimum is 1):
        uint16_t quantity = 1;
        writeIS4320Register(REQ_QTY, quantity);

        // Send the request to the Modbus Slave:
        writeIS4320Register(REQ_EXECUTE, 1);

        // Read back the result/status of the operation:
        uint16_t status = readIS4320Register(RES_STATUS);

        if (status == 2) {
            // OK! The request was sent and a response was received
            // Read the data:
            uint16_t holdingRegisterData = readIS4320Register(RES_DATA1);
            printf("Holding Register 0 content = %d\r\n", holdingRegisterData);
        }
        else if (status == 3) {
            // Timeout: no response from the Modbus Slave
            printf("Timeout, the slave did not answer.\r\n");
        }
        else if (status == 4) {
            printf("Broadcast message sent.\r\n");
        }
        else if (status == 5) {
            printf("The value in the REQ_SLAVE register is not valid.\r\n");
        }
        else if (status == 6) {
            printf("The value in the REQ_FC register is not valid.\r\n");
        }
        else if (status == 7) {
            printf("The value in the REQ_QTY register is not valid.\r\n");
        }
        else if (status == 8) {
            printf("There was a Frame Error.\r\n");
        }
        else if (status == 201) {
            printf("Modbus Exception Code 1: Illegal Function.\r\n");
        }
        else if (status == 202) {
            printf("Modbus Exception Code 2: Illegal Data Address.\r\n");
        }
        else if (status == 203) {
            printf("Modbus Exception Code 3: Illegal Data Value.\r\n");
        }
        else if (status == 204) {
            printf("Modbus Exception Code 4: Server Device Failure.\r\n");
        }
        else {
            printf("Unknown Error\r\n");
        }

        // Wait 1 second before the next Request, to avoid stressing the Modbus Slave:
        HAL_Delay(1000);
    }
}
```

---

## More Info

- [IS4320 product page](https://www.inacks.com/is4320): datasheet (ISDOC141) and purchase
- [Kappa4320Ard product page](https://www.inacks.com/kappa4320ard): user manual (ISDOC160) and purchase
- [INACKS website](https://www.inacks.com)
