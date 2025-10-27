# day5_the-smart-insurance-premium-evaluator
This program is designed to calculate an insurance premium based on customer gender, age ,health condition.It uses nested if else statements and logical operators to determine eligibility and premium amount .The program assigns different base premiums for different age groups and adds conditions for health status.
#include <stdio.h>
int main() {
    int age, health;
    char gender;
    float premium = 0.0;
    
    // Accept inputs
    printf("Enter age: ");
    scanf("%d", &age);
    printf("Enter gender (M/F): ");
    scanf(" %c", &gender);
    printf("Health condition (1-Healthy / 0-Unhealthy): ");
    scanf("%d", &health);
    printf("\nCustomer Details:\n");
    printf("Age: %d\n", age);
    printf("Gender: %c\n", gender);

    // Determine premium based on conditions
    if (age < 25) {
        if (health == 1) {
            premium = 5000;
            printf("Health: Healthy\n");
        } else {
            printf("Health: Unhealthy\n");
            printf("Status: Not Eligible for Insurance\n");
            return 0;
        }
    } 
    else if (age >= 25 && age <= 40) {
        if (health == 1) {
            premium = 7000;
            printf("Health: Healthy\n");
        } else {
            premium = 9500;
            printf("Health: Unhealthy\n");
        }
    } 
    else if (age >= 41 && age <= 60) {
        if (health == 1) {
            premium = 10000;
            printf("Health: Healthy\n");
        } else {
            premium = 13000;
            printf("Health: Unhealthy\n");
        }
    } 
    else if (age > 60) {
        if (health == 1) {
            premium = 15000;
            printf("Health: Healthy\n");
        } else {
            printf("Health: Unhealthy\n");
            printf("Status: Not Eligible for Insurance\n");
            return 0;
        }
    }

    // Apply 10% discount if female
    if (gender == 'F' || gender == 'f') {
        premium = premium - (premium * 0.10);
    }

    printf("Final Premium: ₹%.2f\n", premium);

    return 0;
}
