# CONTACTOS

Para saber más sobre mí o si estas interesado en contratarme, contáctame por los siguientes contactos: 

- __Correo electrónico__: rm047097@gmail.com
- __GitHub__: @Ruben20252026

# Ejemplo de código en Java

Aquí tienes un ejemplo sobre un código hecho en Java: 

```Java

public class BucleFor {
    public static void main(String[] args) {
        Scanner sc = new Scanner (System.in);
        System.out.println("Introduce un numero: ")
        int resp = sc.nextint();
        
        for (int num = resp; num <= 20; num++)
    
            if (num % 2 == 0) {
                continue;
            }
            System.out.println(num);

            if (num == 20) {
                break;
            }
        }
            System.out.println("Bucle terminado");
        sc.close();
    }
}
```

