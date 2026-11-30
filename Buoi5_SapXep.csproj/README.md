1. Xác định Input và Output
- Input: Một mảng các số nguyên
+ Độ dài mảng
+ Giá trị từng phần
- Output: Mảng sau khi đã được sắp xếp theo thứ tự tăng dần
+ Không được dùng các hàm sắp xếp có sẵn của ngôn ngữ
+ Độ phức tạp bộ nhớ (không gian) phải nhỏ nhất có thể
2. Xác định giải thuật
- dùng giải thuật sắp xếp
+ Với một phần tử ở vị trí i, nút con trái của nó nằm ở vị trí 2i + 1 và nút con phải nằm ở vị trí 2i + 2.
3. Mã giả
  Hàm vunDong(nums, n, i):
    Lặp vô hạn:
        lonNhat = i
        trai = 2 * i + 1
        phai = 2 * i + 2

   Nếu trai < n và nums[trai] > nums[lonNhat]:
            lonNhat = trai

   Nếu phai < n và nums[phai] > nums[lonNhat]:
            lonNhat = phai

  Nếu lonNhat != i:
            Đổi chỗ nums[i] và nums[lonNhat]
            i = lonNhat
   Ngược lại:
            Thoát vòng lặp

Hàm heapSort(nums):
    n = độ dài của nums


   Với i chạy từ (n / 2 - 1) giảm dần về 0:
        vunDong(nums, n, i)


  Với i chạy từ (n - 1) giảm dần về 1:
        Đổi chỗ nums[0] và nums[i]
        vunDong(nums, i, 0)

  Trả về nums
  4. Demo với mảng 5 phần tử 
  Giai đoạn 1: Xây dựng Max-Heap
  Giai đoạn 2: Trích xuất phần tử lớn nhất về cuối mảng
  5. Mã nguồn chạy chương trình (C#)
  using System;

public class Solution
{
    // Hàm vun đống (Max-Heap) viết bằng vòng lặp để giữ bộ nhớ O(1)
    private void Heapify(int[] nums, int n, int i)
    {
        while (true)
        {
            int largest = i;
            int left = 2 * i + 1;
            int right = 2 * i + 2;

            if (left < n && nums[left] > nums[largest])
            {
                largest = left;
            }
            if (right < n && nums[right] > nums[largest])
            {
                largest = right;
            }

            if (largest != i)
            {
                int temp = nums[i];
                nums[i] = nums[largest];
                nums[largest] = temp;

                i = largest; // Tiếp tục kiểm tra nhánh con vừa bị thay đổi
            }
            else
            {
                break;
            }
        }
    }

    public int[] SortArray(int[] nums)
    {
        int n = nums.Length;

        // Bước 1: Xây dựng Max-Heap
        for (int i = n / 2 - 1; i >= 0; i--)
        {
            Heapify(nums, n, i);
        }

        // Bước 2: Đưa dần phần tử lớn nhất về cuối mảng và vun đống lại
        for (int i = n - 1; i > 0; i--)
        {
            int temp = nums[0];
            nums[0] = nums[i];
            nums[i] = temp;

            Heapify(nums, i, 0);
        }

        return nums;
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        int[] nums = { 4, 10, 3, 5, 1 };

        Console.Write("Mang ban dau: ");
        foreach (int x in nums)
        {
            Console.Write(x + " ");
        }
        Console.WriteLine();

        Solution sol = new Solution();
        sol.SortArray(nums);

        Console.Write("Mang sau khi sap xep: ");
        foreach (int x in nums)
        {
            Console.Write(x + " ");
        }
        Console.WriteLine();
    }
}

