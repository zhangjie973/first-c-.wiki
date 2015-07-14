// client.cpp : Defines the entry point for the application.
//

#include "stdafx.h"
#include <string>
#include <string.h>
#include <iostream>
#include <winsock2.h>
#include <tchar.h>
#pragma comment(lib , "Ws2_32.lib")
using namespace std;
#include <windows.h>
#include <time.h>



HANDLE hCom;  //全局变量，串口句柄 
 
/****************************************/
//串口打开函数
BOOL open_com()
{
	hCom = CreateFile("COM7", GENERIC_READ, 0, NULL, OPEN_EXISTING, 0, NULL); 
	
	if(hCom == (HANDLE)-1)  
	{  
		printf("打开COM失败!\n");  
		return FALSE;  
	} 
	
	return TRUE;
}
/****************************************/
//串口配置函数
void set_com()
{
	DCB dcb;  

	SetupComm(hCom, 8192, 8192); //输入缓冲区和输出缓冲区的大小都是1024  
 	
	GetCommState(hCom, &dcb);  
	dcb.BaudRate = 115200; //波特率为9600  
	dcb.ByteSize = 8; //每个字节有8位  
	dcb.Parity = NOPARITY; //无奇偶校验位  
	dcb.StopBits =0; //1个停止位  
	SetCommState(hCom, &dcb);  
 
	PurgeComm(hCom,PURGE_TXCLEAR|PURGE_RXCLEAR);  
}
/****************************************/
//串口读函数
BOOL read_com(char *str, int n)
{  
	DWORD wCount;//读取的字节数  
	BOOL bReadStat;  

	bReadStat=ReadFile(hCom, str, n, &wCount, NULL);  
	if(!bReadStat)  
	{  
		printf("读串口失败!\n");  
		return FALSE;  
	}  

	printf("%s", str);//打印接收的字符串
	return TRUE;
}
/****************************************/




/*******************************************/
//关闭串口
/*BOOL CloseHandle(
			Handle h0bject;	 
				 )*/
//主函数
int _tmain(int argc, _TCHAR* argv[])
{
	//int i;
	char buff[8192] = {0}; //存访文本字符初始化

	WSADATA wsaData;
//	FILE *pfile; //文本指针	
 //   int file;
	//从串口读数据


	struct type_22_data
	{
		double n;
//		double e;
		char buff[8192] ; //存访文本字符初始化
	};

	int i;
	double a[10]={1069129.674594 ,1069196.155614 ,1069308.868762,1069366.982747 ,1069490.305822 ,1069934.827776,1084785.074395 ,1084717.683639 ,1084667.108854,1084617.59633};
    struct type_22_data d1={0,0,""};//定义数据结构并初始化



	//通过UDP发送数据
	if(WSAStartup(MAKEWORD(2,1), &wsaData))
	{ 
		printf("winsock init failed!\n");
		return 1;
	}
	struct sockaddr_in server;
	int len = sizeof(server);
	server.sin_family = AF_INET;
	server.sin_port = htons(9000); /* 服务器监听端口 */
    server.sin_addr.s_addr =htonl(INADDR_BROADCAST); //广播的地址
    BOOL bBoardcast = TRUE;
	SOCKET sock_fd = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);
	setsockopt(sock_fd, SOL_SOCKET, SO_BROADCAST, (char*)&bBoardcast, sizeof(bBoardcast));//广播需要对sockopt进行初始化
	//实现发送功能
while(1)
	{
		//Sleep(100);
		//读取文本字段
       	 /*if ((pfile= fopen ("C:\\wen.txt","r"))==NULL)
		 {
		 printf("can not open this file\n");
		 exit(0);
		 }	 
	    i = 0;
	    file=fgetc(pfile);
	   while(file!=EOF)
	   {
		 buff[i++] = (char)file;
		 putchar(file);
		 file=fgetc(pfile);
	   }
       fclose(pfile); */ 
	open_com();
	set_com();
	read_com(d1.buff, 8192); 
	CloseHandle(hCom);
		
   	srand (time(NULL));
	i=rand()%10;
	d1.n=a[i];//随机传送的差分修正量
	
		
	  if(sendto(sock_fd,(char *)&d1,sizeof(struct type_22_data),  0, (struct sockaddr*)&server, sizeof(struct sockaddr))!= SOCKET_ERROR) //发送语句
	  {
	    	cout<<"\nsend succeed"<<endl;
	  }
	  else
	  {
		cout<<"\nsend error"<<endl;
	  }
	}


	return 0;
}

