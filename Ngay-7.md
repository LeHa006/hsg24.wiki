[string2.docx](https://github.com/user-attachments/files/18807050/string2.docx)
# Xâu sang số:
VD1: 
string a = "234";
int x = stoi(a);
VD2:
string a="23456789";
int x= stoll(a);

# Số sang xâu
int n = 23456;
string s = to_string(n);

# Lấy xâu con:
string a= "1234";
string b = a.substr(2, 2) //a.substr(pos,n) Bắt đầu từ chỉ số pos, lấy n kí tự.
string b=a.substr(2) //Cắt từ chỉ số 2 đến cuối

# Một số hàm xoá:
- str.erase(int pos, int n): xóa n ký tự của chuỗi str kể từ vị trí pos; nếu không quy định giá trị n thì tất cả các ký tự của từ vị trí pos trở đi sẽ bị xóa.
- a.erase(0, a.find_first_not_of(' ')); // Xoa cac dau cách đầu xâu đến khi nào gặp kí tự khác cách.
- remove(s.begin(), s.end(),' '); // removing all the whitespaces
# Tìm xâu 
int found = str.find("x", pos); //tìm xâu x kể từ vị trí pos đến cuối chuỗi
if(found != string::npos) => trả về found chính là vị trí xuất hiện đầu tiên của chuỗi x trong chuỗi str. 
else => Không tồn tại chuỗi x trong chuỗi str. 

