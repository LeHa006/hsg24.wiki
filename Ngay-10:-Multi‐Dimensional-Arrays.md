[Mang 2 chieu up.docx](https://github.com/user-attachments/files/19139842/Mang.2.chieu.up.docx)

    int m = 2;
    int n = 3;
    int a[m][n] = {
            {1, 2, 3},
            {4, 5, 6},
        };
    int i, j;

    a[1][2] = 101;
    for(i = 0; i < m; i++){
        for(j = 0; j < n; j++)
            cout << a[i][j]+ 100 << "\t"; // 000000
        cout << endl;
    }