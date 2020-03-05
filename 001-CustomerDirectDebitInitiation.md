## CustomerDirectDebitInitiation

Mensaje que el acreedor envía a su entidad ya sea en nombre propio o a través de un presentador para proceder al cobro a uno o varios deudores en otra entidad de crédito. 

### Ejemplo de creación de una remesa SEPA

```C#
// A incluir:           
// using AeatModelos;


// EJEMPLO CUMPLIMENTACIÓN DECLARACIÓN MODELO 303.

var taxFormID = "Mod303e19v10_10";

dynamic modelo = RegistroMod.CrearEmpaquetable(taxFormID,
    "2019", "2T");

dynamic pagina1 = modelo.Paginas.Empaquetables[0];

pagina1["TipoDeclaracion"].Valor = "U"; // DOMICILIADA

// Iva repercutido 21%
pagina1["07"].Valor = 8360.16;  // Base
pagina1["08"].Valor = 21;       // Tipo
pagina1["09"].Valor = 1755.62;  // Cuota


// Iva soportado bienes corrientes
pagina1["28"].Valor = 797.83;   // Base
pagina1["29"].Valor = 167.56;   // Cuota

// Iva soportado bienes inversión
pagina1["30"].Valor = 371.16;   // Base
pagina1["31"].Valor = 77.94;    // Cuota

pagina1["NIF"].Valor = "19000000L";
pagina1["Nombre"].Valor = "FULANO";
pagina1["ApellidosRazonSocial"].Valor = "SOTANEZ MENGANEZ";

var pagina3 = modelo.InsertaPagina(3);

// Cuenta del banco
pagina3["IBAN"].Valor = "ES8599386297246999218706";


File.WriteAllText(@"C:\Users\usuario\Desktop\mod303.test", modelo.AFichero(),
Encoding.GetEncoding("ISO-8859-1"));
```


