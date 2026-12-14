Tutotrial 07 - answers

Question 1 

a) Random rand = new Random();
   PrintWriter out = new PrintWriter(new FileOutputStream("integer.txt"));

    for (int i = 0; i < 10; i++) {
    out.println(rand.nextInt(1001)); 
    }
    out.close();

b) Scanner in = new Scanner(new FileInputStream("integer.txt"));
    int max = Integer.MIN_VALUE;

    System.out.print("Integers in text file: ");
    while (in.hasNextInt()) {
        int num = in.nextInt();
        System.out.print(num + " ");
        if (num > max) {
            max = num;
        }
    }
    System.out.println("\nLargest integer: " + max);
    in.close();

c) Random rand = new Random();
   ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("integer.dat"));

   for (int i = 0; i < 10; i++) {
   out.writeInt(rand.nextInt(1001));
   }
   out.close();

d) ObjectInputStream in = new ObjectInputStream(new FileInputStream("integer.dat"));
    int sum = 0;
    int count = 0;

    System.out.print("Integers in binary file: ");
    try {
        while (true) {
            int num = in.readInt();
            System.out.print(num + " ");
            sum += num;
            count++;
        }
    } catch (EOFException e) {
        
    }
    in.close();

    double average = (double) sum / count;
    System.out.println("\nAverage: " + average);

Question 2 

a) PrintWriter out = new PrintWriter(new FileOutputStream("d:\\data\\matrix.txt")); //backslash 

b) try {
   PrintWriter out = new PrintWriter(new FileOutputStream("data.txt"));
   out.close();
   } catch (IOException e) {
   System.out.println("Problem with file output");
   }

c) int num;
   ObjectInputStream a = new ObjectInputStream(new FileInputStream("data.dat"));
   num = a.readInt();
   a.close();

d) ObjectOutputStream o = new ObjectOutputStream(new FileOutputStream("data.dat"));
   o.writeChar('A');
   o.close();

Question 4 

import java.io.*;
import java.util.Scanner;

public class BinarySentenceConverter {
    public static void main(String[] args) {
        Scanner keyboard = new Scanner(System.in);
        System.out.print("Enter a sentence: ");
        String sentence = keyboard.nextLine();

        // 1. Convert sentence to 8-bit binary and write to data.txt
        try {
            PrintWriter out = new PrintWriter(new FileOutputStream("data.txt"));
            
            for (int i = 0; i < sentence.length(); i++) {
                char c = sentence.charAt(i);
                // Convert char to binary string and pad with leading zeros to ensure 8 bits
                String binary = String.format("%8s", Integer.toBinaryString(c)).replace(' ', '0');
                out.print(binary + " ");
            }
            out.close();
            System.out.println("Binary data saved to data.txt.");
        } catch (IOException e) {
            System.out.println("Error writing to file: " + e.getMessage());
        }

        // 2. Read binary from data.txt and convert back to sentence
        try {
            Scanner fileIn = new Scanner(new FileInputStream("data.txt"));
            StringBuilder decodedSentence = new StringBuilder();

            while (fileIn.hasNext()) {
                String binaryString = fileIn.next();
                // Parse base-2 string back into an integer, then cast to char
                int charCode = Integer.parseInt(binaryString, 2);
                decodedSentence.append((char) charCode);
            }
            fileIn.close();

            System.out.println("Decoded sentence from file: " + decodedSentence.toString());
        } catch (FileNotFoundException e) {
            System.out.println("File not found: " + e.getMessage());
        }
        
        keyboard.close();
    }
}
