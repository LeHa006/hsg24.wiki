https://blog.28tech.com.vn/cpp-kieu-pair

[pair tuple.docx](https://github.com/user-attachments/files/19514613/pair.tuple.docx)

Lưu 3 số đi kèm với nhau
tuple<int, int, int> t{1, 2, 3};
cout << get<0>(t); //1
cout << get<1>(t); //2
tuple><string, int, string> t = make_tuple(“java”, 100, “python”);
