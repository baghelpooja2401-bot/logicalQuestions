Logical Questions DSA:

Q1 Accept a number from user - if it is divisible by 3 print “fun” , if it is divisible 
by 7 print “buzz” 
and if it is divisible by both(3,7) print “fun -buzz” . [ Two answer] 
Sol:first way to solve:
package logical;

import java.util.*;

public class fun {
	public static void main(String[] args) {
		int no;
		Scanner sc = new Scanner(System.in);
		System.out.println("Enter a number");
		no = sc.nextInt();
		if (no % 3 == 0 && no % 7 == 0) {
			System.out.println("fun buzz");
		} else if (no % 3 == 0) {
			System.out.println("fun");
		} else if (no % 7 == 0) {
			System.out.println("buzz");
}	}
}
second way:
package logical;

import java.util.Scanner;

public class fun2 {
	public static void main(String[] args) {
		int no;
		Scanner sc = new Scanner(System.in);
		System.out.println("Enter a number");
		no = sc.nextInt();
		if (no % 3 == 0) {
			System.out.println("fun ");
		}
		if (no % 7 == 0) {
			System.out.println(" buzz");
		}
}

}


Q2. Accept a start number from user and end number from user. Print all  odd 
number between start and end number. [ Two Answer] 
sol:first way:
package logical;

public class oddnum {
	public static void main(String[] args) {
	int s = 3, e = 30;
		for (int i = s; i < e; i++) {
			if (i % 2 != 0) {
				System.out.println("add no btw start to end is" + i);}
		}
    }
}
second way:
package logical;

import java.util.Scanner;

public class addnum2 {
	public static void main(String[] args) {
		int s, e;
		Scanner sc = new Scanner(System.in);
		System.out.println("Enter no. s");
		s = sc.nextInt();
		System.out.println("Enter no. e");
		e = sc.nextInt();
		boolean b = isoddnum(s);
		if (b == false)
			s = s + 1;
		for (int i = s; i <= e; i += 2) {
			System.out.println(i);
		}
	}
	public static boolean isoddnum(int n) {
	return n % 2 != 0;
	}

}
Q3. Accept a number from user and check if it is palindrome number or not eg 
(121) 
Q4. Accept a term  from user and print Fibonacci series. 
package logical;

import java.util.*;

public class fibonacci {
	public static void main(String[] args) {
		int s;
		System.out.println("enter term");
		Scanner sc = new Scanner(System.in);
		s = sc.nextInt();
		int a = 0;
		int b = 1;
		int c;
		System.out.print(a + " " + b);
	for (int i = 1; i <= s - 2; i++) {
		c = a + b;
		System.out.print(" " + c + " ");
			a = b;
			b = c;
			System.out.print(" ");
		}
	}

}


