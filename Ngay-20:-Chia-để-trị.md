#include <bits/stdc++.h>

using namespace std;

double power(double x, int n) {
    if (n == 0) return 1;
    double temp = power(x, n / 2);
    if (n % 2 == 0) return temp * temp;
    else return x * temp * temp;
}

int main(){
    freopen("bai1.inp", "r", stdin);
    freopen("bai1.out", "w", stdout);
    double x;
    int n;
    cin >> x >> n;
    cout << power(x, n);
    return 0;
}

/*
int binarySearch(int array[], int left, int right, int x)
{
    // neu chi so left > right dung lai va return -1 khong co ket qua
    if (left > right) return -1;

    // tim chi so o giua cua mang
    int mid = (left + right) / 2;

    // neu so can tim bang so o giua cua mang thi return
    if (x == array[mid])
        return mid;

    // neu so can tim nho hon so o giua cua mang thi tim sang nua ben trai
    if (x < array[mid])
        return binarySearch(array, left, mid - 1, x);

    // neu so can tim lon hon so o giua cua mang thi tim sang nua ben phai
    if (x > array[mid])
        return binarySearch(array, mid + 1, right, x);
}
*/
//bai 2
/*
int binarySearch(const vector<int>& arr, int l, int r, int x) {
    if (r >= l) {
        int mid = l + (r - l) / 2;
        if (arr[mid] == x) return mid;
        if (arr[mid] > x) return binarySearch(arr, l, mid - 1, x);
        return binarySearch(arr, mid + 1, r, x);
    }
    return -1;
}

int main()
{
    vector<int> arr = {2, 5, 8, 12, 16, 23, 38, 56, 72, 91};
    int x = 23;
    int result = binarySearch(arr, 0, arr.size() - 1, x);
    cout << arr.size() - 1;
    if (result == -1) {
        cout << "Phan tu " << x << " khong co trong mang." << endl;
    } else {
        cout << "Phan tu " << x << " duoc tim thay tai chi so: " << result << endl;
    }


}
*/
//Bai 3
/*
int partition(vector<int>& arr, int low, int high) {
    int pivot = arr[high];
    int i = (low - 1);
    cout << i << endl;
    for (int j = low; j <= high - 1; j++) {
        if (arr[j] < pivot) {
            i++;
            swap(arr[i], arr[j]);
        }
    }
    swap(arr[i + 1], arr[high]);
    return (i + 1);
}

void quickSort(vector<int>& arr, int low, int high) {
    if (low < high) {
        int pi = partition(arr, low, high);
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}
int main() {
    vector<int> arr = {12, 11, 13, 5, 6, 7};
    quickSort(arr, 0, arr.size() - 1);
    cout << "Mang da sap xep: ";
    for (int num : arr)
        cout << num << " ";
    cout << endl;
    return 0;
}


//Bai 4
/*
void merge(vector<int>& arr, int left, int mid, int right) {
    int n1 = mid - left + 1;
    int n2 = right - mid;
    vector<int> L(n1), R(n2);

    for (int i = 0; i < n1; i++)
        L[i] = arr[left + i];
    for (int j = 0; j < n2; j++)
        R[j] = arr[mid + 1 + j];

    int i = 0, j = 0, k = left;
    while (i < n1 && j < n2) {
        if (L[i] <= R[j]) {
            arr[k++] = L[i++];
        } else {
            arr[k++] = R[j++];
        }
    }
    while (i < n1) {
        arr[k++] = L[i++];
    }
    while (j < n2) {
        arr[k++] = R[j++];
    }
}

void mergeSort(vector<int>& arr, int left, int right) {
    if (left >= right)
        return;
    int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid);
    mergeSort(arr, mid + 1, right);
    merge(arr, left, mid, right);
}

int main() {
    vector<int> arr = {12, 11, 13, 5, 6, 7};
    mergeSort(arr, 0, arr.size() - 1);
    cout << "Mang da sap xep: ";
    for (int num : arr)
        cout << num << " ";
    cout << endl;
    return 0;
}
*/
//Bai 5

/*

// Ham tim day con co tong lon nhat vat qua diem giua
int maxCrossingSum(const vector<int>& arr, int l, int m, int r) {
    long long left_sum = LLONG_MIN;
    long long sum = 0;
    for (int i = m; i >= l; i--) {
        sum += arr[i];
        if (sum > left_sum) {
            left_sum = sum;
        }
    }

    long long right_sum = LLONG_MIN;
    sum = 0;
    for (int i = m + 1; i <= r; i++) {
        sum += arr[i];
        if (sum > right_sum) {
            right_sum = sum;
        }
    }

    return left_sum + right_sum;
}

// Ham chinh tim day con co tong lon nhat
int maxSubArraySum(const vector<int>& arr, int l, int r) {
    if (l == r) return arr[l]; // Dieu kien dung

    int m = l + (r - l) / 2;

    // Ket qua la max cua (trai, phai, vat qua)
    return max({
        maxSubArraySum(arr, l, m),        // Ket qua ben trai
        maxSubArraySum(arr, m + 1, r),    // Ket qua ben phai
        maxCrossingSum(arr, l, m, r)      // Ket qua vat qua giua
    });
}

int main() {
    vector<int> arr = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    cout << "Tong lon nhat cua day con la: " << maxSubArraySum(arr, 0, arr.size() - 1) << endl;
    return 0;
}
*/
//Bai 6
/*
int findMax(const std::vector<int>& arr, int l, int r) {
    if (l == r) return arr[l];
    int mid = l + (r - l) / 2;
    int max_left = findMax(arr, l, mid);
    int max_right = findMax(arr, mid + 1, r);
    return std::max(max_left, max_right);
}
*/
