%%writefile student_list.c
#include <stdio.h>
#include <stdlib.h>

#define SUBJECTS 5

struct Student {
    int id;
    float marks[SUBJECTS];
    float average;
    struct Student *next;   /* points to the next student */
};

/* Reads a number between min and max, asking again if the input is wrong */
float readNumber(const char *prompt, float min, float max) {
    float value;
    int result, c;

    while (1) {
        printf("%s", prompt);
        result = scanf("%f", &value);
        if (result == EOF) exit(0);
        while ((c = getchar()) != '\n' && c != EOF);   /* clear the line */
        if (result == 1 && value >= min && value <= max)
            return value;
        printf("Invalid input. Enter a value from %.0f to %.0f.\n", min, max);
    }
}

struct Student *findStudent(struct Student *head, int id) {
    while (head != NULL && head->id != id)
        head = head->next;
    return head;
}

void printStudent(const struct Student *s) {
    int i;
    printf("ID: %d | Marks:", s->id);
    for (i = 0; i < SUBJECTS; i++)
        printf(" %.1f", s->marks[i]);
    printf(" | Average: %.2f\n", s->average);
}

/* Creates a new node and links it at the end of the list */
void addStudent(struct Student **head) {
    int i, id;
    float total = 0;
    char prompt[40];
    struct Student *newNode, **link = head;

    id = (int)readNumber("Enter student ID: ", 1, 999999);
    if (findStudent(*head, id) != NULL) {
        printf("This ID already exists.\n");
        return;
    }

    newNode = malloc(sizeof *newNode);
    if (newNode == NULL) {
        printf("Memory allocation failed.\n");
        return;
    }
    newNode->id = id;

    for (i = 0; i < SUBJECTS; i++) {
        sprintf(prompt, "Marks of subject %d (0-100): ", i + 1);
        newNode->marks[i] = readNumber(prompt, 0, 100);
        total += newNode->marks[i];
    }
    newNode->average = total / SUBJECTS;
    newNode->next = NULL;

    while (*link != NULL)
        link = &(*link)->next;
    *link = newNode;
    printf("Student added.\n");
}

void displayAll(const struct Student *head) {
    if (head == NULL) {
        printf("No records.\n");
        return;
    }
    while (head != NULL) {
        printStudent(head);
        if (head->next != NULL)
            printf("   -> next student: %d\n", head->next->id);
        else
            printf("   -> next student: NULL\n");
        head = head->next;
    }
}

void freeList(struct Student *head) {
    while (head != NULL) {
        struct Student *temp = head;
        head = head->next;
        free(temp);
    }
}

int main(void) {
    struct Student *head = NULL, *found;
    int choice;

    setvbuf(stdout, NULL, _IONBF, 0);   /* show prompts immediately in Colab */

    do {
        printf("\n1. Add student\n2. Display all\n3. Search by ID\n4. Exit\n");
        choice = (int)readNumber("Enter choice: ", 1, 4);

        if (choice == 1) {
            addStudent(&head);
        } else if (choice == 2) {
            displayAll(head);
        } else if (choice == 3) {
            found = findStudent(head, (int)readNumber("Enter ID: ", 1, 999999));
            if (found != NULL)
                printStudent(found);
            else
                printf("Student not found.\n");
        }
    } while (choice != 4);

    freeList(head);
    return 0;
}
