// qrplus_test.cpp : 定义控制台应用程序的入口点。
//

#include "stdafx.h"
#include <iostream>
#include "qrplus.h"
#include <shlobj.h>

using namespace std;

#define GUID_LEN 64  


int _tmain(int argc, _TCHAR* argv[])
{	
	Cqrplus qrp;
	int i = 0;
	CString str;
	cin>>i;
	i = MyGetGUID(str);
	printf("%d",i);
	wcout<<(LPCTSTR)str<<endl;
	cin>>i;
	GetDocumentPath(str);
	wcout<<(LPCTSTR)str<<endl;
	cin>>i;
	i = SaveKeyFolderPath(str);
	wcout<<(LPCTSTR)str<<endl;
	cout<<i;
	cin>>i;
	//TCHAR filedirectory[256];
	//sprintf(filedirectory, "%s\zyl1213", str);
	//i = CreateDirectory(filedirectory, NULL);
	//cout<<i;
	//sprintf(filedirectory, "%s\zyl1213\\%s", str , g_lpszSVKey);
	//cout<<filedirectory<<endl;
	GetPathdata(str , g_lpszSVKey);
	wcout<<(LPCTSTR)str<<endl;
	cin>>i;
	return 0;
}
