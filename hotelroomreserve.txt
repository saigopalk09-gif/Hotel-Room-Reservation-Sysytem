#include <iostream>
#include <string>
using namespace std;

class Hotel
{
public:
    int room[10], id[10], days[10];
    string name[10];
    int nextID;

    Hotel()
    {
        nextID = 1001;

        for (int i = 0; i < 10; i++)
        {
            room[i] = 101 + i;
            id[i] = 0;
        }
    }

    void displayRooms()
    {
        cout << "\nRoom Status:\n";

        for (int i = 0; i < 10; i++)
        {
            cout << "Room " << room[i] << " - ";

            if (id[i] == 0)
                cout << "Available\n";
            else
                cout << "Booked\n";
        }
    }

    void bookRoom()
    {
        int r, d;

        cout << "\nEnter room number (101-110): ";
        cin >> r;

        if (r < 101 || r > 110)
        {
            cout << "Invalid room number!\n";
            return;
        }

        int i = r - 101;

        if (id[i] != 0)
        {
            cout << "Room is already booked!\n";
            return;
        }

        cout << "Enter number of days: ";
        cin >> d;

        if (d < 1 || d > 30)
        {
            cout << "Invalid number of days!\n";
            return;
        }

        cout << "Enter customer name: ";
        cin.ignore();
        getline(cin, name[i]);

        if (name[i] == "")
        {
            cout << "Name cannot be empty!\n";
            return;
        }

        days[i] = d;
        id[i] = nextID;

        cout << "\nRoom booked successfully!\n";
        cout << "Reservation ID: " << id[i] << endl;
        cout << "Customer Name: " << name[i] << endl;
        cout << "Total Bill: Rs. " << d * 1500 << endl;

        nextID++;
    }

    void searchBooking()
    {
        int n;

        cout << "\nEnter reservation ID: ";
        cin >> n;

        for (int i = 0; i < 10; i++)
        {
            if (id[i] == n && id[i] != 0)
            {
                cout << "\nReservation Details:\n";
                cout << "Customer Name: " << name[i] << endl;
                cout << "Room Number: " << room[i] << endl;
                cout << "Days: " << days[i] << endl;
                cout << "Total Bill: Rs. " << days[i] * 1500 << endl;
                return;
            }
        }

        cout << "Reservation not found!\n";
    }

    void cancelBooking()
    {
        int n;

        cout << "\nEnter reservation ID to cancel: ";
        cin >> n;

        for (int i = 0; i < 10; i++)
        {
            if (id[i] == n && id[i] != 0)
            {
                id[i] = 0;

                cout << "Reservation cancelled successfully!\n";
                cout << "Room is now available.\n";
                return;
            }
        }

        cout << "Reservation not found!\n";
    }

    void displayBookings()
    {
        cout << "\nAll Current Reservations:\n";

        for (int i = 0; i < 10; i++)
        {
            if (id[i] != 0)
            {
                cout << "\nReservation ID: " << id[i] << endl;
                cout << "Customer Name: " << name[i] << endl;
                cout << "Room Number: " << room[i] << endl;
                cout << "Days: " << days[i] << endl;
                cout << "Total Bill: Rs. " << days[i] * 1500 << endl;
            }
        }
    }
};

int main()
{
    Hotel h;
    int choice;

    do
    {
        cout << "\n===== HOTEL ROOM RESERVATION SYSTEM =====\n";
        cout << "1. View Rooms\n";
        cout << "2. Book Room\n";
        cout << "3. Search Reservation\n";
        cout << "4. Cancel Reservation\n";
        cout << "5. View All Reservations\n";
        cout << "6. Exit\n";

        cout << "Enter your choice: ";
        cin >> choice;

        switch (choice)
        {
        case 1:
            h.displayRooms();
            break;

        case 2:
            h.bookRoom();
            break;

        case 3:
            h.searchBooking();
            break;

        case 4:
            h.cancelBooking();
            break;

        case 5:
            h.displayBookings();
            break;

        case 6:
            cout << "Thank you for using the system!\n";
            break;

        default:
            cout << "Invalid choice!\n";
        }

    } while (choice != 6);

    return 0;
}