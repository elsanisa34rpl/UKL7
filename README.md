# UKL7
     package com.mycompany.ukl7;

     import java.util.Scanner;
     import java.util.ArrayList;

     /**
    *
    * @author LOQ
    <img width="1097" height="785" alt="Screenshot 2025-12-03 233113" src="https://github.com/user-attachments/assets/f9a6820d-8982-49ca-91cf-114b24577da0" />
 */
           public class UKL7 {

       public static void main(String[] args) {
      


       
        Scanner input = new Scanner(System.in);

        ArrayList<String> nama = new ArrayList<>();
        ArrayList<Integer> hargaProduksi = new ArrayList<>();
        ArrayList<Integer> hargaJual = new ArrayList<>();
        ArrayList<Integer> jumlahTerjual = new ArrayList<>();

        System.out.print("Masukkan jumlah jenis cookies: ");
        int jumlah = Integer.parseInt(input.nextLine());

        for (int i = 0; i < jumlah; i++) {
            System.out.println("\nCookies ke-" + (i + 1));

            System.out.print("Nama cookies: ");
            nama.add(input.nextLine());

            System.out.print("Harga produksi per bungkus: ");
            hargaProduksi.add(Integer.parseInt(input.nextLine()));

            System.out.print("Harga jual per bungkus: ");
            hargaJual.add(Integer.parseInt(input.nextLine()));

            System.out.print("Jumlah terjual: ");
            jumlahTerjual.add(Integer.parseInt(input.nextLine()));
        }

        System.out.println("\n-----------------------------------------------------------");
        System.out.println("Nama Cookies | Total Biaya | Total Pendapatan | Laba/Rugi | Status");
        System.out.println("-----------------------------------------------------------");

        int totalKeseluruhan = 0;
        int labaTertinggi = Integer.MIN_VALUE;
        String cookiesLabaTertinggi = "";

        for (int i = 0; i < jumlah; i++) {
            int totalBiaya = hargaProduksi.get(i) * jumlahTerjual.get(i);
            int totalPendapatan = hargaJual.get(i) * jumlahTerjual.get(i);
            int labaRugi = totalPendapatan - totalBiaya;

            String status;
            if (labaRugi > 0) status = "Laba";
            else if (labaRugi < 0) status = "Rugi";
            else status = "Impas";

            if (labaRugi > labaTertinggi) {
                labaTertinggi = labaRugi;
                cookiesLabaTertinggi = nama.get(i);
            }

            totalKeseluruhan += labaRugi;

            System.out.printf("%-15s | Rp%,10d | Rp%,14d | Rp%,8d | %s\n",
                    nama.get(i), totalBiaya, totalPendapatan, labaRugi, status);
        }

        System.out.println("-----------------------------------------------------------");
        System.out.printf("Total Laba/Rugi Keseluruhan: Rp%,d\n", totalKeseluruhan);
        System.out.printf("Cookies dengan Laba Tertinggi: %s (Rp%,d)\n",
                cookiesLabaTertinggi, labaTertinggi);
    }<img width="1097" height="785" alt="Screenshot 2025-12-03 233113" src="https://github.com/user-attachments/assets/88fa83e8-3141-4e09-a311-e3c0252e1966" />

}

            



