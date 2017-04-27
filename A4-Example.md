~~~
#include <iostream>
#include <string>

using namespace std;

const string NUMBER_PROMPT = "Enter a minimum and maximum number: ";
const string CONTINUE_PROMPT = "Continue? (y,n)";

//Takes a string and outputs each letter, one line at a time
void cutString(const string & input) {
    for (int i = 0;i < input.size(); i++) {
        cout << input.substr(i,1) << endl;
    }
}

bool cont() {
    char response;
    cout << CONTINUE_PROMPT;
    cin >> response;

    //Asks the user if they would like to continue. Typing y or Y will return true, all else false
    return (response == 'y' || response == 'Y') ? true: false;
}

int main() {
    bool response = true;
    int min, max = 0;

    //Outputs all numbers in a number range specified by user
    //Calls cont() function, if cont() returns false, loop ends
    while (response) {
        cout << NUMBER_PROMPT;
        cin >> min >> max;
        for (int i = min; i <= max; i++) {
            cout << "I: " << i << endl;
        } 
        response = cont();
    }

    string response_str;
    
    do {
    
        cout << "Input string: " << endl;
        //cin >> response_str;
        cin.ignore();
        getline(cin,response_str);
        cutString(response_str);
        response = cont();
        

    } while (response);
    
    return 0;
}
~~~