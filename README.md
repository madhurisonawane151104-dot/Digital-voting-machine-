#include <stdint.h>
#include <stdbool.h>
#include <stdio.h>    // needed for sprintf()

// --- Mock hardware functions (replace with MCU-specific) ---
uint8_t readButtonA(void);      
uint8_t readButtonB(void);
void EEPROM_Write(uint16_t addr, uint16_t data);
uint16_t EEPROM_Read(uint16_t addr);
void LCD_Print(const char *s);
void delay_ms(uint16_t ms);

// --- Addresses in EEPROM ---
#define ADDR_A 0x00
#define ADDR_B 0x02

// --- Debounce ---
bool debounce(uint8_t (*btnFunc)(void)) {
    if (btnFunc()) {
        delay_ms(20);
        if (btnFunc()) return true;
    }
    return false;
}

int main() {
    uint16_t votesA = EEPROM_Read(ADDR_A);
    uint16_t votesB = EEPROM_Read(ADDR_B);

    while (1) {
        if (debounce(readButtonA)) {
            votesA++;
            EEPROM_Write(ADDR_A, votesA);
        }

        if (debounce(readButtonB)) {
            votesB++;
            EEPROM_Write(ADDR_B, votesB);
        }

        char buff[32];
        sprintf(buff, "A:%u  B:%u", votesA, votesB);
        LCD_Print(buff);

        delay_ms(200);
    }
}
