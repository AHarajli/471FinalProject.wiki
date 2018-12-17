Welcome to the 471FinalProject wiki!
import java.io.BufferedReader;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;
import java.util.ArrayList;
import java.util.Scanner;

public class EquiJoinTester {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		String result = nonUniqueString();
		// System.out.println(build1kString());
		ArrayList<Object> array = new ArrayList<>();
		ArrayList<Object> array2 = new ArrayList<>();
		ArrayList<Object> array3 = new ArrayList<>();
		array = buildUniqueLong2();

		Scanner input;
		Scanner input2;
		try {
			input = new Scanner(new FileInputStream("471redo.txt"));
			input2 = new Scanner(new FileInputStream("471redo2.txt"));
			while (input.hasNext() == true) {
				array2.add(input.next());
			}
			while (input2.hasNext() == true) {
				array3.add(input2.next());
			}
		} catch (FileNotFoundException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		Array_Joins_Array join = new Array_Joins_Array(array2, array3);
		Hash_Joins_Array join2 = new Hash_Joins_Array(array2, array3);
		join.printArray3();
		join2.printHash();

		// System.out.println(array3.toString());

	}

	public static int nonUniqueInt() {
		int i = (int) (Math.random() * 26) + 1;
		return i;
	}

	public static String nonUniqueString() {
		int i = nonUniqueInt();
		String letter = null;
		if (i == 1)
			letter = "a";
		if (i == 2)
			letter = "b";
		if (i == 3)
			letter = "c";
		if (i == 4)
			letter = "d";
		if (i == 5)
			letter = "e";
		if (i == 6)
			letter = "f";
		if (i == 7)
			letter = "g";
		if (i == 8)
			letter = "h";
		if (i == 9)
			letter = "i";
		if (i == 10)
			letter = "j";
		if (i == 11)
			letter = "k";
		if (i == 12)
			letter = "l";
		if (i == 13)
			letter = "m";
		if (i == 14)
			letter = "n";
		if (i == 15)
			letter = "o";
		if (i == 16)
			letter = "p";
		if (i == 17)
			letter = "q";
		if (i == 18)
			letter = "r";
		if (i == 19)
			letter = "s";
		if (i == 20)
			letter = "t";
		if (i == 21)
			letter = "u";
		if (i == 22)
			letter = "v";
		if (i == 23)
			letter = "w";
		if (i == 24)
			letter = "x";
		if (i == 25)
			letter = "y";
		if (i == 26)
			letter = "z";
		return letter;
	}

	public static String build1kString() {

		String b = nonUniqueString();
		String longerString = b;
		for (int t = 0; t < 1000; t++) {
			longerString = b.concat(longerString);
		}
		return longerString;

	}

	public static ArrayList buildUniqueLong() {
		ArrayList<Object> arr = new ArrayList<>();
		for (long i = 1001; i < 1101; i++) {
			arr.add(i);
		}
		return arr;

	}

	public static ArrayList buildUniqueLong2() {
		ArrayList<Object> arr = new ArrayList<>();
		for (long i = 2001; i < 2101; i++) {
			arr.add(i);
		}
		return arr;

	}

}
import java.util.ArrayList;

public class Array_Joins_Array {
	ArrayList<Object> array1 = new ArrayList<>();
	ArrayList<Object> array2 = new ArrayList<>();
	ArrayList<Object> array3 = new ArrayList<>();
	
	public Array_Joins_Array(ArrayList<Object> FirstArray,ArrayList<Object> SecondArray) {
		super();

		array1=FirstArray;
		array2=SecondArray;
		count();
	}
	
	
	/*
	 * method used to combine the 1d arrays and record the time every insertion takes. 
	 */
	public void count() {
		System.out.println(array2.size());
		for(int i =0; i<array2.size();i++) {
			long begin = System.nanoTime();
			array1.add(array2.get(i));
			long end = System.nanoTime();
			array3.add(end-begin);
			
		}
	}
	public void printArray3() {
		
		System.out.println(array3.toString());
	}
	
	
	
}
import java.util.ArrayList;
import java.util.Hashtable;

public class Hash_Joins_Array {
	ArrayList<Object> array1 = new ArrayList<>();
	ArrayList<Object> OverflowTable = new ArrayList<>();
	ArrayList<Object> array3 = new ArrayList<>();
	Hashtable<Object, Object> TableS = new Hashtable<Object, Object>(10000); // sets hashtable size to 10000
	int x = 13;

	public Hash_Joins_Array(ArrayList<Object> FirstArray,ArrayList<Object> SecondArray) {
		super();
		// TODO Auto-generated constructor stub
		array1=FirstArray;
		for(int i =0; i<SecondArray.size();i++) {
			TableS.put(i, SecondArray.get(i));
			}
		
	}
	public void count() {
		
		for(int i =0; i<array1.size();i++) {
			long begin = System.nanoTime();
			TableS.put(i, array1.get(i));
			long end = System.nanoTime();
			array3.add(end-begin);
		}
	}
	public void printHash() {
		count();
		System.out.println(array3.toString());
	}

}
