#include <iostream>
#include <fstream>
#include <sstream>
#include <iomanip>
#include <vector>
using namespace std;

// Function to calculate federal tax based on annual salary
double calcFederalTax(double salary) {
    if (salary < 5000) return 0;
    else if (salary < 10000) return salary * 0.06;
    else if (salary < 20000) return salary * 0.15;
    else if (salary < 40000) return salary * 0.20;
    else if (salary < 60000) return salary * 0.25;
    else return salary * 0.30;
}

int main() {
    ifstream infile("employees.txt");
    if (!infile) {
        cerr << "Error: could not open file!" << endl;
        return 1;
    }

    string ssn, first, middle, last, retireFlag;
    double annualSalary;
    int covered;

    cout << left << setw(12) << "SSN" 
         << setw(25) << "Name"
         << right << setw(15) << "Monthly Pay" << endl;
    cout << string(55, '-') << endl;

    while (infile >> ssn >> first >> middle >> last >> annualSalary >> covered >> retireFlag) {
        // Reformat name
        string fullName = last + ", " + first + " " + middle[0] + ".";

        // Gross salary per year
        double gross = annualSalary;

        // Federal tax
        double fedTax = calcFederalTax(gross);

        // State tax = 6% of gross
        double stateTax = gross * 0.06;

        // Health insurance
        double insurance = covered * 100.0;

        // Retirement
        double retirement = (retireFlag == "Y") ? gross * 0.06 : 0.0;

        // Net annual pay
        double netAnnual = gross - fedTax - stateTax - insurance - retirement;

        // Monthly pay
        double monthly = netAnnual / 12.0;

        cout << left << setw(12) << ssn 
             << setw(25) << fullName
             << right << setw(15) << fixed << setprecision(2) << monthly << endl;
    }

    infile.close();
    return 0;
}
