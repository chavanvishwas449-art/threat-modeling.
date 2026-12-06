# threat-modeling.
this project help to rate the threat level .
   GNU nano 9.1                                                    stride
#include <iostream>
#include <string>
using namespace std;

int main() {
    string component, threat, stride;
    int likelihood, impact;

    cout << "Enter component: ";
    getline(cin, component);

    cout << "Enter threat: ";
    getline(cin, threat);

    cout << "Enter STRIDE category (S/T/R/I/D/E): ";
    getline(cin, stride);

    cout << "Enter likelihood (1-5): ";
    cin >> likelihood;

    cout << "Enter impact (1-5): ";
    cin >> impact;

    if (likelihood < 1 || likelihood > 5 || impact < 1 || impact > 5) {
        cout << "Invalid value. Likelihood and impact must be between 1 and 5.
";
        return 1;
    }

    int risk = likelihood * impact;
    string level;

    if (risk <= 6)
        level = "Low";
    else if (risk <= 12)
        level = "Medium";
    else
        level = "High";

    cout << "
--- AI Threat Record ---
";
    cout << "Component: " << component << "
";
    cout << "Threat: " << threat << "
";
    cout << "STRIDE: " << stride << "
";
    cout << "Risk score: " << risk << "
";
    cout << "Risk level: " << level << "
";

    return 0;
}




