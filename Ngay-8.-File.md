[bai 14 doc ghi file.docx](https://github.com/user-attachments/files/18918169/bai.14.doc.ghi.file.docx)
 
Nhung thu vien:
iostream
fstream

ghi vao file

    ofstream outFile("out.txt");

    outFile << 111 << endl;

    outFile << 222 << endl;

    outFile << 333 << endl;

    outFile.close();
   
 Doc du lieu tu file

    ifstream inFile("data/out.txt");

    string s;

    while (getline (inFile, s)) {

      cout << s << "\n";

    }

Sinh số ngẫu nhiên:
![image](https://github.com/user-attachments/assets/8383a7f4-62d2-410e-9bd3-325093cda242)

 