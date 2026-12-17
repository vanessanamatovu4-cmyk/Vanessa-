#include <stdio.h>
#include <string.h>

int main() {
    char status[50] = "";
    char level[20] = "";
    float price = 12.34;
    double newPrice = 0.0;
    char currency = '$';

    printf("Enter your status (student / not student): ");
    fgets(status, sizeof(status), stdin);
    status[strcspn(status, "\n")] = '\0';

    printf("Enter your level (senior / junior): ");
    fgets(level, sizeof(level), stdin);
    level[strcspn(level, "\n")] = '\0';

    if (strcmp(status, "student") == 0) {
        if (strcmp(level, "senior") == 0) {
            printf("Students receive 10%% discount\n");
            printf("Seniors receive 20%% discount\n");
            newPrice = price * 0.7;
        } else {
            printf("Students receive 10%% discount\n");
            newPrice = price * 0.9;
        }
    } else {
        if (strcmp(level, "senior") == 0) {
            printf("Seniors receive 20%% discount\n");
            newPrice = price * 0.8;
        } else {
            printf("No discount applies\n");
            newPrice = price;
        }
    }

    printf("You have to pay %c%.3lf in order to watch the movie\n", currency, newPrice);
    return 0;
}
