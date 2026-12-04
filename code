#include <iostream>
#include <string>
using namespace std;

class Delivery {
public:
    int orderId;
    string customerName;
    string product;
    string status;
    string proof;
    string returnReason;

    void addOrder() {
        cout << "\nEnter Order ID: ";
        cin >> orderId;

        cin.ignore();

        cout << "Enter Customer Name: ";
        getline(cin, customerName);

        cout << "Enter Product Name: ";
        getline(cin, product);

        status = "Pending";
        proof = "Not Available";
        returnReason = "None";

        cout << "\nOrder Added Successfully!\n";
    }

    void confirmDelivery() {
        cout << "\nEnter Delivery Proof (OTP/Photo ID): ";
        getline(cin, proof);

        status = "Delivered";

        cout << "Delivery Confirmed Successfully!\n";
    }

    void returnOrder() {
        cin.ignore();

        cout << "\nEnter Return Reason: ";
        getline(cin, returnReason);

        status = "Returned";

        cout << "Return Recorded Successfully!\n";
    }

    void displayOrder() {
        cout << "\n----- DELIVERY DETAILS -----\n";
        cout << "Order ID: " << orderId << endl;
        cout << "Customer: " << customerName << endl;
        cout << "Product: " << product << endl;
        cout << "Status: " << status << endl;
        cout << "Delivery Proof: " << proof << endl;
        cout << "Return Reason: " << returnReason << endl;
    }
};

int main() {
    Delivery d[100];
    int choice, count = 0, id, index;

    do {
        cout << "\n===== LAST-MILE DELIVERY TRACKER =====\n";
        cout << "1. Add New Order\n";
        cout << "2. Confirm Delivery\n";
        cout << "3. Return Order\n";
        cout << "4. View All Orders\n";
        cout << "5. Exit\n";

        cout << "\nEnter Your Choice: ";
        cin >> choice;

        switch (choice) {

        case 1:
            if (count < 100) {
                d[count].addOrder();
                count++;
            } else {
                cout << "Order Limit Reached!\n";
            }
            break;

        case 2:
            cout << "Enter Order ID: ";
            cin >> id;

            index = -1;

            for (int i = 0; i < count; i++) {
                if (d[i].orderId == id) {
                    index = i;
                    break;
                }
            }

            if (index != -1 && d[index].status == "Pending") {
                cin.ignore();
                d[index].confirmDelivery();
            } else {
                cout << "Order Not Found or Already Processed!\n";
            }
            break;

        case 3:
            cout << "Enter Order ID: ";
            cin >> id;

            index = -1;

            for (int i = 0; i < count; i++) {
                if (d[i].orderId == id) {
                    index = i;
                    break;
                }
            }

            if (index != -1 && d[index].status != "Returned") {
                d[index].returnOrder();
            } else {
                cout << "Order Not Found or Already Returned!\n";
            }
            break;

        case 4:
            if (count == 0) {
                cout << "No Orders Available!\n";
            }

            for (int i = 0; i < count; i++) {
                d[i].displayOrder();
            }
            break;

        case 5:
            cout << "Thank You for Using Delivery Tracker!\n";
            break;

        default:
            cout << "Invalid Choice! Try Again.\n";
        }

    } while (choice != 5);

    return 0;
}