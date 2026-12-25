import java.util.Scanner;
 
/**
 * Calcula el área y el perímetro de un rectángulo.
 *
 * Entradas: base y altura (números reales mayores que cero).
 * Proceso:  área = base × altura; perímetro = 2 × (base + altura).
 * Salida:   el área y el perímetro, con dos decimales.
 */
public class Rectangulo {
 
    public static double calcularArea(double base, double altura) {
        return base * altura;
    }
 
    public static double calcularPerimetro(double base, double altura) {
        return 2 * (base + altura);
    }
 
    /** Lee un número aceptando punto o coma decimal (por ejemplo 2.5 o 2,5). */
    private static double leerNumero(Scanner teclado) {
        String texto = teclado.nextLine().trim().replace(',', '.');
        return Double.parseDouble(texto);
    }
 
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);
        double base, altura;
 
        try {
            System.out.print("Ingrese la base: ");
            base = leerNumero(teclado);
            System.out.print("Ingrese la altura: ");
            altura = leerNumero(teclado);
        } catch (NumberFormatException e) {
            System.out.println("Error: debe ingresar un número.");
            return;
        }
 
        if (base > 0 && altura > 0) {
            double area = calcularArea(base, altura);
            double perimetro = calcularPerimetro(base, altura);
            System.out.printf("Área: %.2f%n", area);
            System.out.printf("Perímetro: %.2f%n", perimetro);
        } else {
            System.out.println("Error: la base y la altura deben ser mayores que cero.");
        }
    }
}
