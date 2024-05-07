```
#include <iostream>
#include <string>
#include <limits>
using namespace std;
int main()
{
    int n;
    string line;
    cin >> n;
    cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
    for (int i = 1; i <= n; i++)
    {
        getline(cin, line);
}   }