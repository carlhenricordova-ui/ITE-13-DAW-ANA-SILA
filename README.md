#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <limits.h>

#define TEXT_SIZE 100

/* Basahon ug I check ang mga integer nga gipili sa user. */int readInt(const char *prompt, int min, int max) {
    int value, result, ch;

    while (1) {
        printf("%s", prompt);
        result = scanf("%d", &value);

        while ((ch = getchar()) != '\n' && ch != EOF) {
            /* Limpyohan ang mga nabiling input. */
        }

        if (result == 1 && value >= min && value <= max) {
            return value;
        }

        printf("Mali nga input. Sudlan og number gikan sa %d hangtod %d.\n",
               min, max);
    }}
/* Basahon ang text nga mahimong adunay spaces. */void readText(const char *prompt, char text[], int size) {
    printf("%s", prompt);

    if (fgets(text, size, stdin) == NULL) {
        text[0] = '\0';
        return;
    }

    text[strcspn(text, "\r\n")] = '\0';}
/* Ipakita ang usa ka item pinaagi sa item number. */void displayItemByNumber(int itemNumber) {
    FILE *file = fopen("items.txt", "r");
    char line[300], description[TEXT_SIZE];
    int id, total, current, found = 0;

    if (file == NULL) {
        printf("Wala pa ang items.txt.\n");
        return;
    }

    while (fgets(line, sizeof(line), file) != NULL) {
        if (sscanf(line, "%d|%99[^|]|%d|%d",
                   &id, description, &total, &current) == 4 &&
            id == itemNumber) {
            printf("\nItem number: %d\n", id);
            printf("Description: %s\n", description);
            printf("Total count: %d\n", total);
            printf("Current count: %d\n", current);
            found = 1;
            break;
        }
    }

    fclose(file);

    if (!found) {
        printf("Wala makita ang maong item number.\n");
    }}
/* Ipakita ang tanang item nga ang current count ubos sa 5. */void displayLowStock(void) {
    FILE *file = fopen("items.txt", "r");
    char line[300], description[TEXT_SIZE];
    int id, total, current, found = 0;

    if (file == NULL) {
        printf("Wala pa ang items.txt.\n");
        return;
    }

    printf("\n--- Mga item nga current count ubos sa 5 ---\n");

    while (fgets(line, sizeof(line), file) != NULL) {
        if (sscanf(line, "%d|%99[^|]|%d|%d",
                   &id, description, &total, &current) == 4 &&
            current < 5) {
            printf("%d | %s | Total: %d | Current: %d\n",
                   id, description, total, current);
            found = 1;
        }
    }

    fclose(file);

    if (!found) {
        printf("Walay item nga ubos sa 5.\n");
    }}
/* Ipakita ang tanang item nga naa sa items.txt. */void displayAllItems(void) {
    FILE *file = fopen("items.txt", "r");
    char line[300], description[TEXT_SIZE];
    int id, total, current, found = 0;

    if (file == NULL) {
        printf("Wala pa ang items.txt.\n");
        return;
    }

    printf("\n--- Tanang Inventory Items ---\n");

    while (fgets(line, sizeof(line), file) != NULL) {
        if (sscanf(line, "%d|%99[^|]|%d|%d",
                   &id, description, &total, &current) == 4) {
            printf("%d | %s | Total: %d | Current: %d\n",
                   id, description, total, current);
            found = 1;
        }
    }

    fclose(file);

    if (!found) {
        printf("Wala pay item sa inventory.\n");
    }}
/* Ipakita ang mga opisina nga konektado sa usa ka item number. */void displayOfficesByItem(int itemNumber) {
    FILE *file = fopen("office_users.txt", "r");
    char line[300], officeId[40], officeDescription[TEXT_SIZE];
    int id, employees, found = 0;

    if (file == NULL) {
        printf("Wala pa ang office_users.txt.\n");
        return;
    }

    printf("\n--- Mga opisina nga migamit sa item %d ---\n", itemNumber);

    while (fgets(line, sizeof(line), file) != NULL) {
        if (sscanf(line, "%d|%39[^|]|%99[^|]|%d",
                   &id, officeId, officeDescription, &employees) == 4 &&
            id == itemNumber) {
            printf("Office ID: %s | Description: %s | Employees: %d\n",
                   officeId, officeDescription, employees);
            found = 1;
        }
    }

    fclose(file);

    if (!found) {
        printf("Walay office record para niining item.\n");
    }}
/* Ipakita ang mga item nga konektado sa usa ka Office ID. */void displayItemsByOffice(char searchOfficeId[]) {
    FILE *officesFile = fopen("office_users.txt", "r");
    FILE *itemsFile;
    char officeLine[300], itemLine[300];
    char officeId[40], officeDescription[TEXT_SIZE];
    char itemDescription[TEXT_SIZE];
    int officeItemId, employees;
    int itemId, total, current, found = 0;

    if (officesFile == NULL) {
        printf("Wala pa ang office_users.txt.\n");
        return;
    }

    while (fgets(officeLine, sizeof(officeLine), officesFile) != NULL) {
        if (sscanf(officeLine, "%d|%39[^|]|%99[^|]|%d",
                   &officeItemId, officeId, officeDescription, &employees) == 4 &&
            strcmp(officeId, searchOfficeId) == 0) {

            itemsFile = fopen("items.txt", "r");
            if (itemsFile == NULL) {
                printf("Wala pa ang items.txt.\n");
                fclose(officesFile);
                return;
            }

            while (fgets(itemLine, sizeof(itemLine), itemsFile) != NULL) {
                if (sscanf(itemLine, "%d|%99[^|]|%d|%d",
                           &itemId, itemDescription, &total, &current) == 4 &&
                    itemId == officeItemId) {
                    printf("Item %d | %s | Total: %d | Current: %d\n",
                           itemId, itemDescription, total, current);
                    found = 1;
                    break;
                }
            }

            fclose(itemsFile);
        }
    }

    fclose(officesFile);

    if (!found) {
        printf("Walay item nga nakit-an para sa maong Office ID.\n");
    }}
int main(void) {
    int choice, itemNumber;
    char officeId[40];

    do {
        printf("\n===== DISPLAY INVENTORY =====\n");
        printf("1. Ipakita ang item pinaagi sa item number\n");
        printf("2. Ipakita ang low-stock items (current count < 5)\n");
        printf("3. Ipakita ang tanang items\n");
        printf("4. Ipakita ang mga opisina nga migamit sa usa ka item\n");
        printf("5. Ipakita ang mga item sa usa ka Office ID\n");
        printf("6. Exit\n");

        choice = readInt("Pili ug option: ", 1, 6);

        switch (choice) {
            case 1:
                itemNumber = readInt("Item number: ", 1, INT_MAX);
                displayItemByNumber(itemNumber);
                break;

            case 2:
                displayLowStock();
                break;

            case 3:
                displayAllItems();
                break;

            case 4:
                itemNumber = readInt("Item number: ", 1, INT_MAX);
                displayOfficesByItem(itemNumber);
                break;

            case 5:
                readText("Office ID: ", officeId, sizeof(officeId));
                displayItemsByOffice(officeId);
                break;

            case 6:
                printf("Mogawas na sa display program.\n");
                break;
        }
    } while (choice != 6);

    return 0;}
