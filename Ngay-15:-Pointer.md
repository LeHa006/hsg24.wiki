[bai tap con tro de.docx](https://github.com/user-attachments/files/20260644/bai.tap.con.tro.de.docx)

`#include <bits/stdc++.h>


using namespace std;
int ucln(int a, int b) {
    while (b != 0) {
        int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}

struct hs{
    string ten;
    float diem1;
    float diem2;
    float diem3;
    float diem4;
    float dtb;
} hocsinh1, hocsinh2;

int main()
{
    hs hs1, hs2;
    hs1.ten = "Nguyen Van A";
    hs1.diem1 = 9;
    hs1.diem2 = 9;
    hs1.diem3 = 9;
    hs1.diem4 = 10;
    hs1.dtb = (hs1.diem1 + hs1.diem2 + hs1.diem3*2 + hs1.diem4*3)/7;

    cout << hs1.ten << ": " << hs1.dtb << endl;

    hs a[5];

    a[0].ten = "Nguyen Van B";
    cout << a[0].ten << endl;


    hs *p;
    p = &hs1;
    cout << (*p).ten << endl;
    cout << "Kieu viet khac voi con tro " << p->ten;
    return 0;
}
`
