#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main() {
    string name;
    int age, heartRate, oxygen;
    double height, weight, temperature, bmi;

    cout << "=====================================\n";
    cout << "       HEALTH DETECTION SYSTEM\n";
    cout << "=====================================\n\n";

    cout << "Enter your name: ";
    getline(cin, name);

    cout << "Enter your age: ";
    cin >> age;

    cout << "Enter your height (in meters): ";
    cin >> height;

    cout << "Enter your weight (in kg): ";
    cin >> weight;

    cout << "Enter your heart rate (BPM): ";
    cin >> heartRate;

    cout << "Enter your body temperature (C): ";
    cin >> temperature;

    cout << "Enter your oxygen level (SpO2 %): ";
    cin >> oxygen;

    if (height <= 0 || weight <= 0) {
        cout << "\nInvalid height or weight entered.\n";
        return 1;
    }

    bmi = weight / (height * height);

    cout << fixed << setprecision(2);

    cout << "\n=====================================\n";
    cout << "             HEALTH REPORT\n";
    cout << "=====================================\n";
    cout << "Name: " << name << '\n';
    cout << "Age: " << age << " years\n";
    cout << "BMI: " << bmi << '\n';

    cout << "\n--- BMI Status ---\n";
    if (bmi < 18.5)
        cout << "Underweight\n";
    else if (bmi < 25)
        cout << "Normal range\n";
    else if (bmi < 30)
        cout << "Overweight\n";
    else
        cout << "Obesity range\n";

    cout << "\n--- Heart Rate ---\n";
    cout << heartRate << " BPM\n";
    if (heartRate < 60)
        cout << "Status: Low\n";
    else if (heartRate <= 100)
        cout << "Status: Normal\n";
    else
        cout << "Status: High\n";

    cout << "\n--- Temperature ---\n";
    cout << temperature << " C\n";
    if (temperature < 36.0)
        cout << "Status: Low\n";
    else if (temperature <= 37.5)
        cout << "Status: Normal\n";
    else
        cout << "Status: High\n";

    cout << "\n--- Oxygen Level ---\n";
    cout << oxygen << "% SpO2\n";
    if (oxygen >= 95)
        cout << "Status: Normal\n";
    else if (oxygen >= 90)
        cout << "Status: Low - monitor carefully\n";
    else
        cout << "Status: Very Low - seek medical attention\n";

    cout << "\n=====================================\n";
    cout << "        GENERAL SUGGESTIONS\n";
    cout << "=====================================\n";
    cout << "1. Drink enough water.\n";
    cout << "2. Eat a balanced diet.\n";
    cout << "3. Exercise regularly as appropriate.\n";
    cout << "4. Get adequate sleep.\n";
    cout << "5. Consult a qualified healthcare professional for concerning readings.\n";

    cout << "\nEducational use only. This program does not provide a medical diagnosis.\n";

    return 0;
}
