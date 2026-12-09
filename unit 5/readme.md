// Unit V - Experiment 3: Exception handling with user-defined exceptions
#include <iostream>
#include <string>
#include <stdexcept>
using namespace std;
class InsufficientFunds : public runtime_error { public: InsufficientFunds():runtime_error("Insufficient funds for withdrawal"){} };
class InvalidAmount : public runtime_error { public: InvalidAmount():runtime_error("Amount must be positive"){} };
class BankAccount { string holder; int number; double balance; public: BankAccount(string h,int n,double b):holder(h),number(n),balance(b){if(b<0)throw invalid_argument("Negative opening balance");} void deposit(double x){if(x<=0)throw InvalidAmount();balance+=x;} void withdraw(double x){if(x<=0)throw InvalidAmount();if(x>balance)throw InsufficientFunds();balance-=x;} void display()const{cout<<holder<<" A/C "<<number<<" Balance = "<<balance<<'\n';} };
int main() { try { BankAccount account("John Doe",1001,1000); account.display(); account.deposit(500); account.display(); account.withdraw(2000); account.display(); } catch(const exception& e) { cerr<<"Bank error: "<<e.what()<<'\n'; } try { int x=10,y=0; if(y==0) throw runtime_error("Division by zero is not allowed"); cout<<x/y<<'\n'; } catch(const exception& e) { cerr<<"Math error: "<<e.what()<<'\n'; } }





// Unit V - Experiment 2: Class template calculator
#include <iostream>
#include <stdexcept>
using namespace std;
template<class T> class Calculator { T a,b; public: Calculator(T x,T y):a(x),b(y){} T add()const{return a+b;} T subtract()const{return a-b;} T multiply()const{return a*b;} T divide()const{if(b==T())throw runtime_error("Division by zero");return a/b;} void display()const{cout<<a<<" + "<<b<<" = "<<add()<<"\n"<<a<<" - "<<b<<" = "<<subtract()<<"\n"<<a<<" * "<<b<<" = "<<multiply()<<'\n';} };
int main() { try { Calculator<int> x(10,5); cout<<"Integer calculator\n"; x.display(); cout<<"Division = "<<x.divide()<<"\n\n"; Calculator<double> y(3.14,2.71); cout<<"Double calculator\n"; y.display(); cout<<"Division = "<<y.divide()<<'\n'; } catch(const exception& e) { cerr<<"Error: "<<e.what()<<'\n'; } }



// Unit V - Experiment 1: Function templates
#include <iostream>
using namespace std;
template<class T> T findMax(T a,T b){return a>b?a:b;}
template<class T> T findMin(T a,T b){return a<b?a:b;}
template<class T> void swapValues(T &a,T &b){T t=a;a=b;b=t;}
template<class T> T findMax3(T a,T b,T c){return findMax(findMax(a,b),c);}
template<class T> T findMin3(T a,T b,T c){return findMin(findMin(a,b),c);}
int main() { int a=10,b=20; cout<<"Maximum: "<<findMax(a,b)<<"\nMinimum: "<<findMin(a,b)<<"\nMaximum of 4, 9, 6: "<<findMax3(4,9,6)<<"\nMinimum of 4, 9, 6: "<<findMin3(4,9,6)<<'\n'; swapValues(a,b); cout<<"After swapping: "<<a<<" "<<b<<'\n'; }
