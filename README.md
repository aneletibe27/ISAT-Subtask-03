# ISAT-Subtask-03
// magwinya_orders.cpp
#include <iostream>
#include <string>
#include <iomanip>

const int MAX_ORDERS = 100;

int main() {
    std::string orderID[MAX_ORDERS];
    std::string customer[MAX_ORDERS];
    int quantity[MAX_ORDERS];
    double unitPrice[MAX_ORDERS];
    double totalPrice[MAX_ORDERS];
    int count = 0;

    while (true) {
        std::cout << "\nMagwinya Magic Orders System\n";
        std::cout << "1) Add order\n";
        std::cout << "2) List orders\n";
        std::cout << "3) Find order by ID\n";
        std::cout << "4) Summary (total revenue)\n";
        std::cout << "5) Exit\n";
        std::cout << "Choose (1-5): ";
        int choice;
        if (!(std::cin >> choice)) {
            std::cin.clear();
            std::string skip; std::getline(std::cin, skip);
            std::cout << "Invalid input.\n";
            continue;
        }
        if (choice == 1) {
            if (count >= MAX_ORDERS) {
                std::cout << "Order storage full.\n";
                continue;
            }
            std::cin.ignore(); // flush newline
            std::cout << "Enter order ID: ";
            std::getline(std::cin, orderID[count]);
            std::cout << "Enter customer name: ";
            std::getline(std::cin, customer[count]);
            std::cout << "Enter quantity: ";
            std::cin >> quantity[count];
            std::cout << "Enter unit price: ";
            std::cin >> unitPrice[count];
            totalPrice[count] = quantity[count] * unitPrice[count];
            std::cout << "Order added. Total price = " << totalPrice[count] << '\n';
            ++count;
        } else if (choice == 2) {
            if (count == 0) {
                std::cout << "No orders.\n";
                continue;
            }
            std::cout << std::left << std::setw(12) << "OrderID" 
                      << std::setw(20) << "Customer"
                      << std::setw(10) << "Qty"
                      << std::setw(12) << "UnitPrice"
                      << std::setw(12) << "Total" << "\n";
            for (int i = 0; i < count; ++i) {
                std::cout << std::left << std::setw(12) << orderID[i]
                          << std::setw(20) << customer[i]
                          << std::setw(10) << quantity[i]
                          << std::setw(12) << unitPrice[i]
                          << std::setw(12) << totalPrice[i] << "\n";
            }
        } else if (choice == 3) {
            std::cin.ignore();
            std::string id;
            std::cout << "Enter order ID to find: ";
            std::getline(std::cin, id);
            bool found = false;
            for (int i = 0; i < count; ++i) {
                if (orderID[i] == id) {
                    std::cout << "Order found:\n";
                    std::cout << "Order ID: " << orderID[i] << "\n";
                    std::cout << "Customer: " << customer[i] << "\n";
                    std::cout << "Quantity: " << quantity[i] << "\n";
                    std::cout << "Unit price: " << unitPrice[i] << "\n";
                    std::cout << "Total price: " << totalPrice[i] << "\n";
                    found = true;
                    break;
                }
            }
            if (!found) std::cout << "Order ID not found.\n";
        } else if (choice == 4) {
            double revenue = 0.0;
            for (int i = 0; i < count; ++i) revenue += totalPrice[i];
            std::cout << "Total number of orders: " << count << "\n";
            std::cout << "Total revenue: " << revenue << "\n";
        } else if (choice == 5) {
            std::cout << "Exiting Orders System.\n";
            break;
        } else {
            std::cout << "Invalid option.\n";
        }
    }

    return 0;
}
