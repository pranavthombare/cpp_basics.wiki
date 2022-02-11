# Chapter 1: Printing stuff

Well, I'd not bore you with the syntax of C++. Just run this code 


```
#include<iostream>
#include<string>

using namespace std;

//since I'm on linux(Ubuntu 21.04) I have to use int main.
int main()
{
	//This is how we print a statement in C++
	cout<<"Hello World";
	
	//The main function is of int type, that means it should return a number. 
	//We don't care apart from printing the above line so we return nothing.
	return 0;
}

```

Save the file with .cpp extenstion and run it with the following command

```
g++ -o executable <filename>.cpp
```

Here "executable" is the executable file which you can run like "./executable"

And congratulations!!! You can print stuff in C++. In the next chapter we'll try taking inputs from the user.