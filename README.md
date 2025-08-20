# Water-Level-Monitoring-System
This project simulates a water level monitoring system that can be used in tanks, reservoirs or industrial plants.
#include <stdio.h>

int main() {
    int level;

    printf("Enter Water Level (in percentage 0–100): ");
    scanf("%d", &level);

    if (level < 0 || level > 100) {
        printf("Invalid water level input!\n");
        return 0;
    }

    printf("\n--- Water Level Monitoring System ---\n");

    if (level == 0) {
        printf("Status: Tank is EMPTY ⚠️\n");
    } 
    else if (level > 0 && level <= 25) {
        printf("Status: LOW water level 🚰\n");
    } 
    else if (level > 25 && level <= 50) {
        printf("Status: MEDIUM water level 🌊\n");
    } 
    else if (level > 50 && level <= 75) {
        printf("Status: HIGH water level ✅\n");
    } 
    else if (level > 75 && level < 100) {
        printf("Status: NEAR OVERFLOW ⚡\n");
    } 
    else if (level == 100) {
        printf("Status: OVERFLOW! ❌\n");
    }

    return 0;
}
