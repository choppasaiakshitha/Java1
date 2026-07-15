**Number based problem**
**#Activity1:**
public class Activity1 {
    public static void main(String[] args) {
        int a = 10;
        int b = 20;
        int c = 30;
        System.out.println("Before Change");
        System.out.println("a = " + a + " b = " + b + " c = " + c);
        int temp = a;
        a = c;
        c = b;
        b = temp;
        System.out.println("After Change");
        System.out.println("a = " + a + " b = " + b + " c = " + c) 
        }
        
**Loop based problem**
**#Activity1:**
import java.util.Scanner;
public class CountDigits {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter a number: ");
        int num = sc.nextInt();
        int count = 0;
        int temp = num;
        if (temp == 0) {
            count = 1;
        } else {
            while (temp != 0) {
                count++;
                temp = temp / 10;
            }
        }
        System.out.println("The output is " + count + " digits");
        sc.close();
    }
}

**Array based problems**
**#Activity1:**
import java.util.Scanner;
public class PrintArrayElements {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[] arr = new int[10];
        System.out.println("Enter 10 integer elements:");
        for (int i = 0; i < 10; i++) {
            arr[i] = sc.nextInt();
        }
        System.out.println("The entered elements are:");
        for (int i = 0; i < 10; i++) {
            System.out.print(arr[i] + " ");
        }
        sc.close();
    }
}


**String based problems**
**#Activity1:**
import java.util.Scanner;
public class ReverseString {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter a string: ");
        String str = sc.nextLine();
        String reverse = "";
        for (int i = str.length() - 1; i >= 0; i--) {
            reverse = reverse + str.charAt(i);
        }
        System.out.println("Reversed String: " + reverse);
        sc.close();
    }
}

**Sorting and searching algorithm**
**#Activity1:**
import java.util.Arrays;
import java.util.Scanner;
public class DecreasingOrder {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[] arr = new int[10];
        System.out.println("Enter 10 integers:");
        for (int i = 0; i < 10; i++) {
            arr[i] = sc.nextInt();
        }
        Arrays.sort(arr);
        System.out.println("Elements in decreasing order:");
        for (int i = arr.length - 1; i >= 0; i--) {
            System.out.print(arr[i] + " ");
        }
        sc.close();
    }
}



