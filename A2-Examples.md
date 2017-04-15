    #include <iostream>
    #include <string>
    #include <cmath>
    
    using namespace std;

    int main() {
        bool true_value = false; //1
        bool false_value = false; //0
        int less_than_100 = 99, 
            greater_than_100 = 101,
            one_thousand = 1000,
            two_thousand = 2000;
        string empty = "",
            four_letters = "abcd",
            five_letters = "efghi",
            twenty_six_letters = "abcdefghijklmnopqrstuvwxyz",
            end_alpha = "zzyzx",
            beg_alpha = "aardvark",
            middle_alpha = "octopus";
            
        //This is a single-line comment
    
        /*
        This is a multi-line comment
        Still a multi-line comment
        */
    
        if (true_value == true) {
            cout << "true_value is true" << endl;
        } else {
           cout << "true_value is false" << endl;
        }
    
    
    
        if (!false_value) { //false_value != true
            cout << "false_value is not true" << endl;
        } else {
            cout <<  "false_value is true" << endl;
        }
    
        if (less_than_100 < 100) {
            cout << "less_than_100 is less than 100" << endl;
        } else if (less_than_100 == 100){
            cout << "less_than_100 is equal to 100" << endl;
        } else {
            cout << "less_than_100 is greater than 100" << endl;
        }
    
        if (greater_than_100 > 100) {
            cout << "greater_than_100 is greater than 100" << endl;
        } else {
            cout << "greater_than_100 is less than 100" << endl;
        }
    
        if (one_thousand <= two_thousand) {
            cout << "one_thousand is less than or equal to two_thousand" << endl;
        } else {
            cout << "one_thousand is greater than two_thousand" << endl;
        }
    
        if (two_thousand >= one_thousand) {
            cout << "two_thousand is greater than or equal to one_thousand" << endl;
        } else {
            cout << "two_thousand is less than one_thousand" << endl;
        }
    
        if (empty == "") {
            cout << "empty is an empty string" << endl;
        } else {
            cout << "empty is not an empty string" << endl;
        }
    
        if (end_alpha > beg_alpha) {
            cout << "end_alpha (" << end_alpha << ") is after beg_alpha ("
                << beg_alpha << ") alphabetically" << endl;
        } else {
            cout << "end_alpha (" << end_alpha << ") is before beg_alpha ("
                << beg_alpha << ") alphabetically" << endl;    
        }
        
        if (four_letters.length() < five_letters.length()) {
            cout << "four_letters (" << four_letters << ") is shorter than five_letters ("
                << five_letters << ")" << endl;
        } else {
            cout << "four_letters (" << four_letters << ") is longer than five_letters ("
                << five_letters << ")" << endl;
        }
    
        //Asking for user input
        double number1, number2, number3;
        cout << "Input three numbers with decimals (separated by spaces)" << endl;
        cin >> number1 >> number2 >> number3;

        //Now output the tangent and average
        cout << "Input: " << number1 << " " << number2 << " " << number3 << endl;
        cout << "Tangent of " << number1 << ": " << tan(number1) << endl;
        cout << "Tangent of " << number2 << ": " << tan(number2) << endl;
        cout << "Tangent of " << number3 << ": " << tan(number3) << endl;
        cout << "Average of all 3: " << (number1 + number2 + number3) / 3 << endl;



        cout << endl;
        return 0;
    }