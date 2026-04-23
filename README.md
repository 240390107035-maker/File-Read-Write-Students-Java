// Vedika Patel - 240390107035

import java.io.BufferedWriter;
import java.io.BufferedReader;
import java.io.FileWriter;
import java.io.FileReader;
import java.io.IOException;

public class StudentFileDemo {

    public static void main(String[] args) {

        String fileName = "students.txt";

        BufferedWriter bw = null;
        BufferedReader br = null;

        try {
            // -------- Writing into file --------
            bw = new BufferedWriter(new FileWriter(fileName));

            bw.write("101, Vedika, 85\n");
            bw.write("102, Rahul, 78\n");
            bw.write("103, Priya, 92\n");

            bw.flush();
            System.out.println("Data written to file successfully.\n");

            // -------- Reading from file --------
            br = new BufferedReader(new FileReader(fileName));

            System.out.println("Student Records:");
            String line;

            while ((line = br.readLine()) != null) {
                System.out.println(line);
            }

        } 
        catch (IOException e) {
            System.out.println("IO Error: " + e.getMessage());
        } 
        finally {
            try {
                if (bw != null) bw.close();
                if (br != null) br.close();
            } catch (IOException e) {
                System.out.println("Error closing file: " + e.getMessage());
            }

            System.out.println("\nFile processing completed.");
        }
    }
}
