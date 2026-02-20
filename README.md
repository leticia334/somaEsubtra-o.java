import java.util.Scanner;

public class SomaOuSubtração {
   public static void main (String[] args){
    Scanner sc = new 
    Scanner (System.in);

    int n1,n2;

    System.out.print("digite o primeiro numero: ");
    n1 = sc.nextInt();

    System.out.print("digite o segundo numero: ");
    n2 = sc.nextInt();

    if (n2 >n1){
        System.out.println("soma: " +(n1 +n2));
    } else if (n1 > n2) {
        System.out.println("Subtração: "+ (n1 - n2));
    } else {
        System.out.println("Os numeros são iguais. ");
    }
    sc.close();
}
}
    

