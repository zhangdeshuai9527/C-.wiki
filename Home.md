//////#include<stdio.h>
//////#include<string.h>
//////int main() {
//////	//printf("%d\n",strlen("c:\\text\\32\\text.c"));
//////	printf("%c\n", '\141');
//////	//char arr1[] = "abc";
//////	//char arr2[] = { 'a','b','c', '\0'};//\0是字符串结束标志
//////	//printf("%zd\n", strlen(arr1));
//////	//printf("%zd\n", strlen(arr2));
//////	//return 0;
//////}
////#include<stdio.h>
////#include<string.h>
////int main()
////{
////	int input = 0;
////	printf("加入比特\n");
////	printf("你要好好学习吗(1/0)");
////	scanf_s("%d", &input);
////	if (input == 1)
////		printf("好offer\n");
////	else
////		printf("卖红薯\n");
////	return 0;
//////}
////#include<stdio.h>
////#include<string.h>
////int main()
////{
////	int n = 0;
////	while ( n < 2000)
////	{
////		printf("牛逼%d\n",n);
////		n ++;
////	}
////	if (n >= 2000) {
////		printf("好offer\n");
////	}
////
////}
////#include<stdio.h>
////#include<string.h>
////int Add(int a, int b) 
////{
////	int z = a + b;
////	return z;
////}
////int main()
////{
////	int x = 5;
////	int y = 10;
////	int sum = 0;
////	sum = Add(x, y);
////	printf("%d", sum);
////
////#include<stdio.h>
////#include<string.h>
////int main()
////{
////	int ab[10] = { 1,2,3,4,5,6,7,8,9,10 };
////	int i = 0;
////	while (i < 10)
////	{
////		printf("%d\n", ab[i]);
////		i++;
////	}
////
////#include<stdio.h>
////#include<string.h>
////int main()
////{
////	int  a[10]  ;
////	printf("%d\n", sizeof(a));
////	//int a = 3;
////	//int b = 5;
////	//int c = a ^ b;
////	//printf("%d\n", c);
////	//int a = 3;
////	//int b = a << 3;
////	//printf("%d\n", b);
////
////#include<stdio.h>
////int Max(int x, int y)
////{
////	if (x > y)
////		return x;
////	else
////		return y;
////};
////int Add(int x,int y)
////{
////	int z = x + y;
////	return z;
////}
////int main()   
////{
////	int a;
////	int b;
////	int sum = 0;
////	scanf_s("%d", &a);
////	scanf_s("%d", &b);
////	sum = Add(a, b);
////	printf("%d", sum);
//	//int a;
//	//int b;
//	//int max=0;
//	//
//	//scanf_s("%d", &a);
//	//scanf_s("%d", &b);
//	////max= Max(a, b);
//	//max=(a > b ? a: b);
//	//printf("%d", max);
//	//return 0;
//	//if (a > b)
//	//	printf("%d\n", a);
//	//else
//	//	printf("%d\n", b);
////}
////#include<stdio.h>
////#include<string.h>
////int main()
////{
////
////	//int a = 3.14;
////	//return 0;
////	//int a = 10;
////	//int b = a++;//前置++先使用再++
////	//printf("%d\n%d",a, b);
//////	int a = 100;
//////	int b = ~a;
//////	printf("%d\n", b);
//////	return 0;
////}
////#include <stdio.h>
////{
////
//////#include <windows.h>
//////void gotoxy(int x, int y)
//////{
//////	HANDLE hOut;
//////	COORD pos = { x,y };
//////	hOut = GetStdHandle(STD_OUTPUT_HANDLE);
//////	SetConsoleCursorPosition(hOut, pos);
//////}
//////int main()
//////{
//////	int x = 5;
//////	int y = 5;
//////	gotoxy(5,5);
//////	printf("this is a text");
////
//////}
////#include<stdio.h>
////void test()
////{
////	static int a = 1;
////	a++;
////	printf("%d\n", a);
////}
////int main()
////{
////	int i = 0;
////	while (i<5)
////	{
////		test();
////		i++;
////	}
////	return 0;
//////}
//
//#define _CRT_SECURE_NO_WARNINGS 1
//#include<stdio.h>
//#include<string.h>
//struct Book
//{
//	char name[20];
//	short price;
//};
////#define MAX( X, Y) (X>Y?X:Y)
//////extern int Add(int, int);
//int main()
//{
//	struct Book b1 = { "c语言程序设计",50 };
//	strcpy(b1.name, "c++");//string copy
//	printf("%s\n", b1.name );
//	printf("%d", b1.price);
//	//struct Book* B2 = &B1;
//	//printf("%s\n", B2->name );
//	//printf("%d", B2->price );
//	//return 0;
//
//	//printf("%s\n%d", B1.name, B1.price);
//	//int a = 10;
//	//int* d = &a;
//	//*d = 5;
//	//printf("%d\n", *d);
//	//printf("%d\n", a);
//	//printf("%zd\n", sizeof(a));
//	//printf("%zd\n", sizeof(d));
//	//printf("%zd\n", sizeof(char*));
//	//printf("%zd\n", sizeof(int*));
//	//printf("%zd\n", sizeof(short*));
//	//printf("%zd\n", sizeof(long*));
//
//		//{
//		//	char ch = 'a';
//		//	char* rh = &ch;
//		//	//*rh = 'z';
//		//	//printf("%c", ch);
//		//	printf("%d", sizeof(rh));
//
//
//			//int a = 10;
//			//int* p= &a;
//			////printf("%p\n", &a);
//			////printf("%p",p); 
//			//*p = 20;
//			//printf("%d", a);
//			//int a=10;
//			///*int b;
//			//scanf_s("%d", &a);
//			//scanf_s("%d", &b);*/
//		 //   int c= MAX (a, b);
//			////int c = (a > b ? a : b);
//			//printf("%d", c);
//			//return 0;
//			/*int c = Add(a, b);*/
//			// extern Add;
//			/*printf("%d", c);*/
//			/*extern int g_val;
//			printf("%d", g_val);
//				return 0;*/
//}
//
//
//
//
//
//
//
#include<stdio.h>
#include<string.h>
int main()
{

}

