# **NextLine**
* Lee la entrada, incluyendo el espacio entre las palabras.
* Una vez que la entrada es leer, nextLine() coloca el cursor en la línea siguiente.
* Para la lectura de la totalidad de la línea puede utilizar nextLine().

Ejemplo:

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int cases = sc.nextInt();
        String []str = new String[cases];
        for(int i=0;i<cases;i++){
            str[i]=sc.next();
        }
     }

# **Next**
* Puede leer la entrada sólo hasta el espacio.
* No puede leer dos palabras separadas por un espacio.
* También coloca el cursor en la misma línea después de leer la entrada.

Ejemplo:


    public static void main(String arg[])
    {

        Scanner sc=new Scanner(System.in);
        System.out.println("enter string for c");
        String c=sc.next();
        System.out.println("c is "+c);
        System.out.println("enter string for d");
        String d=sc.next();
        System.out.println("d is "+d);
    }
**Bibliografia:**
https://rstopup.com/cual-es-la-diferencia-entre-next-y-nextline-metodos-de-escaner-de-clase.html