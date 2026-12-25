#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include <time.h>
#include <errno.h>
#include <limits.h>
#ifdef _WIN32
#include <windows.h>
#endif
#define SLOTS 30
#define MAX_RECORDS 2000
#define MAX_TIMESTAMP 253402300799LL /* End of year 9999; bounds arithmetic. */
#define PLATE_SIZE 16
#define DATA_FILE "parking_data.txt"
#define TEMP_FILE "parking_data.tmp"
typedef enum { BIKE = 1, CAR, TRUCK } VehicleType;
typedef enum { PARKED = 1, EXITED } ParkingStatus;
/* Only the field matching VehicleType is used. */
typedef union {
    int engineCC;
    int seatCount;
    int axleCount;
} VehicleDetails;
typedef struct {
    char plate[PLATE_SIZE];
    VehicleType type;
    VehicleDetails details;
} Vehicle;
typedef struct {
    int id;
    Vehicle vehicle;
    int slot;
    long long entryTime;
    long long exitTime;
    long long fee;
    ParkingStatus status;
} ParkingRecord;
typedef struct {
    ParkingRecord records[MAX_RECORDS];
    int count;
5
} ParkingLot;
static const char *typeName(VehicleType type)
{
    switch (type) {
        case BIKE: return "Bike";
        case CAR: return "Car";
        case TRUCK: return "Truck";
        default: return "Unknown";
    }
}
static int hourlyRate(VehicleType type)
{
    switch (type) {
        case BIKE: return 20;
        case CAR: return 40;
        case TRUCK: return 60;
        default: return 0;
    }
}
static int detailValue(const Vehicle *v)
{
    switch (v->type) {
        case BIKE: return v->details.engineCC;
        case CAR: return v->details.seatCount;
        case TRUCK: return v->details.axleCount;
        default: return 0;
    }
}
static int validDetail(VehicleType type, int value)
{
    switch (type) {
        case BIKE: return value >= 1 && value <= 3000;
        case CAR: return value >= 1 && value <= 12;
        case TRUCK: return value >= 2 && value <= 20;
        default: return 0;
    }
}
static void setDetail(Vehicle *v, int value)
{
    switch (v->type) {
        case BIKE: v->details.engineCC = value; break;
        case CAR: v->details.seatCount = value; break;
        case TRUCK: v->details.axleCount = value; break;
        default: break;
    }
}
/* Read whole lines, reject an overlong line, and handle EOF cleanly. */
static int readLine(const char *prompt, char *buffer, size_t size)
{
    for (;;) {
        int c;
        size_t n;
        printf("%s", prompt);
        fflush(stdout);
        if (!fgets(buffer, (int)size, stdin)) return 0;
        n = strlen(buffer);
        if (n && buffer[n - 1] == '\n') {
            buffer[--n] = '\0';
            if (n && buffer[n - 1] == '\r') buffer[n - 1] = '\0';
            return 1;
6
        }
        if (feof(stdin)) return 1;
        while ((c = getchar()) != '\n' && c != EOF) {}
        puts("Input is too long. Try again.");
        if (c == EOF) return 0;
    }
}
static int parseNumber(const char *s, long long min, long long max,
                       long long *value)
{
}
    char *end;
    long long n;
    errno = 0;
    n = strtoll(s, &end, 10);
    if (s == end || errno == ERANGE) return 0;
    while (isspace((unsigned char)*end)) ++end;
    if (*end || n < min || n > max) return 0;
    *value = n;
    return 1;
static int readInt(const char *prompt, int min, int max, int *value)
{
    char line[128];
    long long n;
    while (readLine(prompt, line, sizeof line)) {
        if (parseNumber(line, min, max, &n)) {
            *value = (int)n;
            return 1;
        }
        printf("Enter a whole number from %d to %d.\n", min, max);
    }
    return 0;
}
/* Treat spaces and hyphens as formatting, so TN-38 AB 1234 == TN38AB1234. */
static int normalizePlate(const char *input, char out[PLATE_SIZE])
{
    size_t n = 0;
    int letter = 0, digit = 0;
    for (; *input; ++input) {
        unsigned char ch = (unsigned char)*input;
        if (ch == ' ' || ch == '-') continue;
        if (n >= PLATE_SIZE - 1) return 0;
        if (ch >= '0' && ch <= '9') digit = 1;
        else if ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z'))
            letter = 1;
        else return 0;
        out[n++] = (char)toupper(ch);
    }
    out[n] = '\0';
    return n >= 3 && letter && digit;
}
static int readPlate(char plate[PLATE_SIZE])
{
    char line[128];
    while (readLine("Vehicle registration number: ", line, sizeof line)) {
        if (normalizePlate(line, plate)) return 1;
        puts("Use 3-15 letters/digits with at least one letter and one digit.");
    }
    return 0;
}
static int activeRecord(const ParkingLot *lot, const char *plate)
7
{
    int i;
    for (i = 0; i < lot->count; ++i)
        if (lot->records[i].status == PARKED &&
            strcmp(lot->records[i].vehicle.plate, plate) == 0)
            return i;
    return -1;
}
static int slotRecord(const ParkingLot *lot, int slot)
{
    int i;
    for (i = 0; i < lot->count; ++i)
        if (lot->records[i].status == PARKED && lot->records[i].slot == slot)
            return i;
    return -1;
}
static int firstFreeSlot(const ParkingLot *lot)
{
    int slot;
    for (slot = 1; slot <= SLOTS; ++slot)
        if (slotRecord(lot, slot) == -1) return slot;
    return 0;
}
static long long currentTime(void)
{
    time_t now = time(NULL);
    if (now == (time_t)-1) return -1;
    return (long long)now;
}
static void formatTime(long long stamp, char out[32])
{
    time_t t = (time_t)stamp;
    struct tm *info;
    if ((long long)t != stamp) {
        strcpy(out, "Unavailable");
        return;
    }
    info = localtime(&t);
    if (!info || !strftime(out, 32, "%d-%m-%Y %H:%M:%S", info))
        strcpy(out, "Unavailable");
}
/* All rates are per started hour; at least one hour is charged. */
static long long billableHours(long long seconds)
{
    long long hours = seconds / 3600 + (seconds % 3600 != 0);
    return hours > 0 ? hours : 1;
}
static long long calculateFee(VehicleType type, long long seconds)
{
    return billableHours(seconds) * hourlyRate(type);
}
/* Save after each transaction. Replace the old file only after a complete write. */
static int saveData(const ParkingLot *lot)
{
    FILE *fp = fopen(TEMP_FILE, "w");
    int i, ok = 1;
    if (!fp) return 0;
    if (fprintf(fp, "PARKING_V1 %d\n", lot->count) < 0) ok = 0;
    for (i = 0; ok && i < lot->count; ++i) {
8
        const ParkingRecord *r = &lot->records[i];
        if (fprintf(fp, "%d %s %d %d %d %lld %lld %lld %d\n",
                    r->id, r->vehicle.plate, (int)r->vehicle.type,
                    detailValue(&r->vehicle), r->slot, r->entryTime,
                    r->exitTime, r->fee, (int)r->status) < 0) ok = 0;
    }
    if (fclose(fp) != 0) ok = 0;
    if (ok) {
#ifdef _WIN32
        ok = MoveFileExA(TEMP_FILE, DATA_FILE,
                         MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH) != 0;
#else
#endif
    }
        ok = rename(TEMP_FILE, DATA_FILE) == 0;
    if (!ok) remove(TEMP_FILE);
    return ok;
}
/* Read a bounded number of space-separated fields from a saved record. */
static int splitFields(char *line, char *fields[], int expected)
{
    int count = 0;
    char *token = strtok(line, " \t\r\n");
    while (token) {
        if (count >= expected) return 0;
        fields[count++] = token;
        token = strtok(NULL, " \t\r\n");
    }
    return count == expected;
}
/* Reject corrupt files rather than silently deleting or replacing their data. */
static int loadData(ParkingLot *lot)
{
    FILE *fp;
    char line[256], *fields[9], plate[PLATE_SIZE];
    long long count, n[8];
    int i, j;
    lot->count = 0;
    errno = 0;
    fp = fopen(DATA_FILE, "r");
    if (!fp) return errno == ENOENT;
    if (!fgets(line, sizeof line, fp) || !strchr(line, '\n') ||
        !splitFields(line, fields, 2) || strcmp(fields[0], "PARKING_V1") ||
        !parseNumber(fields[1], 0, MAX_RECORDS, &count)) goto corrupt;
    for (i = 0; i < count; ++i) {
        ParkingRecord r = {0};
        if (!fgets(line, sizeof line, fp) || !strchr(line, '\n') ||
            !splitFields(line, fields, 9)) goto corrupt;
        if (!normalizePlate(fields[1], plate) || strcmp(plate, fields[1]))
            goto corrupt;
        for (j = 0; j < 8; ++j)
            if (!parseNumber(fields[j == 0 ? 0 : j + 1], 0, LLONG_MAX, &n[j]))
                goto corrupt;
        /* n: id, type, detail, slot, entry, exit, fee, status */
        if (n[0] != i + 1 || n[1] < BIKE || n[1] > TRUCK ||
            n[2] > INT_MAX || !validDetail((VehicleType)n[1], (int)n[2]) ||
            n[3] < 1 || n[3] > SLOTS || n[4] <= 0 ||
            n[4] > MAX_TIMESTAMP || n[5] > MAX_TIMESTAMP ||
            (n[7] != PARKED && n[7] != EXITED)) goto corrupt;
        r.id = (int)n[0];
        strcpy(r.vehicle.plate, plate);
        r.vehicle.type = (VehicleType)n[1];
        setDetail(&r.vehicle, (int)n[2]);
        r.slot = (int)n[3];
9
        r.entryTime = n[4];
        r.exitTime = n[5];
        r.fee = n[6];
        r.status = (ParkingStatus)n[7];
        if (r.status == PARKED) {
            if (r.exitTime || r.fee || activeRecord(lot, plate) >= 0 ||
                slotRecord(lot, r.slot) >= 0) goto corrupt;
        } else if (r.exitTime < r.entryTime ||
                   r.fee != calculateFee(r.vehicle.type, r.exitTime - r.entryTime))
            goto corrupt;
        lot->records[lot->count++] = r;
    }
    while (fgets(line, sizeof line, fp)) {
        size_t k;
        for (k = 0; line[k]; ++k)
            if (!isspace((unsigned char)line[k])) goto corrupt;
    }
    if (ferror(fp)) goto corrupt;
    return fclose(fp) == 0;
corrupt:
    fclose(fp);
    return 0;
}
static void showRecord(const ParkingRecord *r)
{
    char entered[32], exited[32];
    formatTime(r->entryTime, entered);
    printf("\nTicket: %04d | Plate: %s | Type: %s | Slot: %02d\n",
           r->id, r->vehicle.plate, typeName(r->vehicle.type), r->slot);
    switch (r->vehicle.type) {
        case BIKE: printf("Engine: %d cc\n", r->vehicle.details.engineCC); break;
        case CAR: printf("Seats: %d\n", r->vehicle.details.seatCount); break;
        case TRUCK: printf("Axles: %d\n", r->vehicle.details.axleCount); break;
        default: break;
    }
    printf("Entry: %s\n", entered);
    if (r->status == EXITED) {
        formatTime(r->exitTime, exited);
        printf("Exit: %s | Fee: Rs.%lld | Status: EXITED\n", exited, r->fee);
    } else puts("Status: PARKED");
}
static void parkVehicle(ParkingLot *lot)
{
    ParkingRecord r = {0};
    int type, detail, slot = firstFreeSlot(lot);
    if (!slot) { puts("Parking lot is full."); return; }
    if (lot->count == MAX_RECORDS) {
        puts("Record capacity reached. No new entries can be saved.");
        return;
    }
    if (!readPlate(r.vehicle.plate)) return;
    if (activeRecord(lot, r.vehicle.plate) >= 0) {
        puts("This vehicle is already parked.");
        return;
    }
    puts("1. Bike (Rs.20/hour)  2. Car (Rs.40/hour)  3. Truck (Rs.60/hour)");
    if (!readInt("Vehicle type: ", BIKE, TRUCK, &type)) return;
    r.vehicle.type = (VehicleType)type;
    switch (r.vehicle.type) {
        case BIKE:
            if (!readInt("Engine capacity (cc): ", 1, 3000, &detail)) return;
            break;
        case CAR:
            if (!readInt("Number of seats: ", 1, 12, &detail)) return;
10
            break;
        default:
            if (!readInt("Number of axles: ", 2, 20, &detail)) return;
            break;
    }
    setDetail(&r.vehicle, detail);
    r.id = lot->count + 1;
    r.slot = slot;
    r.entryTime = currentTime();
    if (r.entryTime <= 0 || r.entryTime > MAX_TIMESTAMP) { puts("System clock is 
unavailable."); return; }
    r.status = PARKED;
    lot->records[lot->count++] = r;
    if (!saveData(lot)) {
        --lot->count;
        puts("Could not save entry. No parking transaction was recorded.");
        return;
    }
    puts("\nVehicle parked successfully. ENTRY TICKET");
    showRecord(&r);
}
static void exitVehicle(ParkingLot *lot)
{
    char plate[PLATE_SIZE];
    int i, confirm;
    long long now, seconds;
    ParkingRecord old, *r;
    if (!readPlate(plate)) return;
    i = activeRecord(lot, plate);
    if (i < 0) { puts("No active vehicle found with that registration."); return; }
    r = &lot->records[i];
    now = currentTime();
    if (now < r->entryTime || now > MAX_TIMESTAMP) {
        puts("System clock is unavailable or earlier than entry. Exit cancelled.");
        return;
    }
    seconds = now - r->entryTime;
    printf("Duration: %lldh %lldm %llds | Billable hours: %lld\n",
           seconds / 3600, (seconds % 3600) / 60, seconds % 60,
           billableHours(seconds));
    printf("Rate: Rs.%d/hour | Total: Rs.%lld\n",
           hourlyRate(r->vehicle.type), calculateFee(r->vehicle.type, seconds));
    if (!readInt("Confirm exit (1 = Yes, 0 = No): ", 0, 1, &confirm)) return;
    if (!confirm) { puts("Exit cancelled."); return; }
    old = *r;
    r->exitTime = now;
    r->fee = calculateFee(r->vehicle.type, seconds);
    r->status = EXITED;
    if (!saveData(lot)) {
        *r = old;
        puts("Could not save exit. Vehicle remains parked.");
        return;
    }
    puts("\nExit recorded successfully. PAYMENT BILL");
    showRecord(r);
    printf("Slot %02d is available again.\n", r->slot);
}
static void listParked(const ParkingLot *lot)
{
    int i, found = 0;
    puts("\n--- CURRENTLY PARKED VEHICLES ---");
    puts("Ticket  Plate            Type    Slot  Entry time");
    for (i = 0; i < lot->count; ++i) {
        const ParkingRecord *r = &lot->records[i];
11
        char entered[32];
        if (r->status != PARKED) continue;
        formatTime(r->entryTime, entered);
        printf("%04d    %-15s  %-6s  %02d    %s\n",
               r->id, r->vehicle.plate, typeName(r->vehicle.type),
               r->slot, entered);
        ++found;
    }
    if (!found) puts("No vehicles are parked.");
    printf("Total occupied: %d/%d\n", found, SLOTS);
}
static void displaySlots(const ParkingLot *lot)
{
    int slot, used = 0;
    puts("\n--- PARKING SLOT MAP ---");
    for (slot = 1; slot <= SLOTS; ++slot) {
        int record = slotRecord(lot, slot);
        if (record >= 0) ++used;
        printf("[%02d:%s] ", slot, record >= 0 ? "FULL" : "FREE");
        if (slot % 5 == 0) putchar('\n');
    }
    printf("Occupied: %d | Available: %d | Total: %d\n", used, SLOTS - used, SLOTS);
}
static void searchVehicle(const ParkingLot *lot)
{
    char plate[PLATE_SIZE];
    int i, found = 0;
    if (!readPlate(plate)) return;
    for (i = lot->count - 1; i >= 0; --i) {
        if (strcmp(lot->records[i].vehicle.plate, plate) == 0) {
            showRecord(&lot->records[i]);
            ++found;
        }
    }
    if (!found) puts("No matching vehicle found.");
    else printf("Matching visits: %d\n", found);
}
static void showHistory(const ParkingLot *lot)
{
    int i, found = 0;
    puts("\n--- COMPLETED PARKING HISTORY ---");
    for (i = lot->count - 1; i >= 0; --i)
        if (lot->records[i].status == EXITED) {
            showRecord(&lot->records[i]);
            ++found;
        }
    if (!found) puts("No completed visits.");
    printf("Completed visits: %d\n", found);
}
static void showSummary(const ParkingLot *lot)
{
    int i, active[4] = {0}, completed[4] = {0}, used = 0, exits = 0;
    long long revenue[4] = {0}, total = 0;
    for (i = 0; i < lot->count; ++i) {
        const ParkingRecord *r = &lot->records[i];
        int type = r->vehicle.type;
        if (r->status == PARKED) { ++active[type]; ++used; }
        else { ++completed[type]; ++exits; revenue[type] += r->fee; total += r->fee; }
    }
    puts("\n--- PARKING SUMMARY (ALL SAVED VISITS) ---");
    printf("Capacity: %d | Parked: %d | Available: %d\n", SLOTS, used, SLOTS - used);
    printf("Occupancy: %.1f%% | Total visits: %d | Completed: %d\n",
12
           100.0 * used / SLOTS, lot->count, exits);
    puts("Type    Parked  Completed  Revenue (Rs.)");
    for (i = BIKE; i <= TRUCK; ++i)
        printf("%-7s %-7d %-10d %lld\n", typeName((VehicleType)i),
               active[i], completed[i], revenue[i]);
    printf("Total recorded revenue: Rs.%lld\n", total);
}
static void showRates(void)
{
    puts("\n--- PARKING RATES ---");
    printf("Bike: Rs.%d/hour\nCar: Rs.%d/hour\nTruck: Rs.%d/hour\n",
           hourlyRate(BIKE), hourlyRate(CAR), hourlyRate(TRUCK));
    puts("Minimum charge: one hour. Partial hours are rounded up.");
}
static void showMenu(void)
{
    puts("\n==========================================");
    puts("       PARKING LOT MANAGEMENT SYSTEM");
    puts("==========================================");
    puts("1. Park vehicle (entry)");
    puts("2. Remove vehicle (exit and billing)");
    puts("3. View parked vehicles");
    puts("4. View parking slot map");
    puts("5. Search vehicle and visit history");
    puts("6. View completed parking history");
    puts("7. View parking and revenue summary");
    puts("8. View parking rates");
    puts("0. Exit program");
}
int main(void)
{
    static ParkingLot lot;
    int choice;
    if (!loadData(&lot)) {
        fprintf(stderr, "Unable to read valid parking data. Existing file was not 
changed.\n");
        return EXIT_FAILURE;
    }
    printf("Parking system ready. Loaded %d visit(s).\n", lot.count);
    for (;;) {
        showMenu();
        if (!readInt("Enter choice: ", 0, 8, &choice)) break;
        switch (choice) {
            case 1: parkVehicle(&lot); break;
            case 2: exitVehicle(&lot); break;
            case 3: listParked(&lot); break;
            case 4: displaySlots(&lot); break;
            case 5: searchVehicle(&lot); break;
            case 6: showHistory(&lot); break;
            case 7: showSummary(&lot); break;
            case 8: showRates(); break;
            case 0: puts("Thank you. All confirmed changes are saved."); return 
EXIT_SUCCESS;
        }
    }
    puts("\nInput ended. All confirmed changes are saved.");
    return EXIT_SUCCESS;
}
