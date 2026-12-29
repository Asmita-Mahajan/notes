## Bubble Sort

Compare adjacent elements: If the current element is greater than the next, swap them.

```java
import java.util.Arrays;
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
        int[] arr={5,2,8,3};
        // System.out.println(Array.toString(arr));
        System.out.println(Arrays.toString(arr));
        bubbleSort(arr);
        System.out.println(Arrays.toString(arr));
        
    }
    public static void bubbleSort(int[] arr){
        int n=arr.length;
        boolean flag;
        for(int i=0;i<n-1;i++){
            flag = false;
            for (int j=0;j<n-1-i;j++){
                if(arr[j]>arr[j+1]){
                    int temp=arr[j+1];
                    arr[j+1]=arr[j];
                    arr[j]=temp;
                    flag=true;
                }
            }
            if(!flag) break; 
        }
    }
}
```

## Selection Sort
How Selection Sort Works
1. Divide array into two parts: a sorted portion (left) and an unsorted portion (right).

2. Find minimum in the unsorted portion.

3. Swap minimum with the first element of the unsorted portion.

4. Expand sorted portion by one element each pass.

5. Repeat until the entire array is sorted.

6. Example: Sorting [64, 25, 12, 22, 11]

7. Pass 1 → [11, 25, 12, 22, 64]

8. Pass 2 → [11, 12, 25, 22, 64]

9. Pass 3 → [11, 12, 22, 25, 64]

10. Pass 4 → [11, 12, 22, 25, 64] (already sorted)

```java
 public static void selectionSort(int[] arr){
        int n= arr.length;
       for(int i=0;i<n-1;i++){
           int minIndex=i;
           for(int j=i+1;j<n;j++){
                if(arr[minIndex]>arr[j])
                    minIndex=j;
           }
           int temp=arr[minIndex];
           arr[minIndex]=arr[i];
           arr[i]=temp;
       }
    }
    ```