## CustomerDirectDebitInitiation

Mensaje que el acreedor envía a su entidad ya sea en nombre propio o a través de un presentador para proceder al cobro a uno o varios deudores en otra entidad de crédito. 

### Ejemplo de creación de una remesa SEPA

```C#

var remesa = new CustomerDirectDebitInitiation() 
{
    MessageIdentification = "00001",
    CreationDateTime = DateTime.Now, // Fecha creación
    RequestedExecutionDate = DateTime.Now.AddDays(15), // Fecha abono 
    Creditor = new CustomerDirectDebitInitiationParty()
    {
        Identification = "ES34000B12959755",
        Name = "IRENE SOLUTIONS SL",
        BIC = "CCRIES2AXXX",
        IBAN = "ES7731127473172720020181",
    },
    DirectDebitTransactions = new System.Collections.Generic.List<CustomerDirectDebitInitiationPayment>() 
    { 
        new CustomerDirectDebitInitiationPayment()
        {
            Currency = "EUR",
            Amount = 181.50m,
            MandateIdentification = "000000000001",
            DateOfSignature = DateTime.Now.AddDays(-15), // Fecha de firma
            Debtor = new CustomerDirectDebitInitiationParty()
            {
                Name = "MISERICORDIA GUTIERREZ FELTRET",
                BIC = "CCRIES2AXXX",
                IBAN = "ES7331127471252720000561",
            },
            Purpose = "CASH",
            RemittanceInformation = new string[1] { "IRENE SOLUTIONS, S.L , factura  000001" }
        }
    }
};

var xml = remesa.GetXml();

File.WriteAllText(@"C:\Users\usuario\Downloads\R000006.xml", Encoding.UTF8.GetString(xml));

```


